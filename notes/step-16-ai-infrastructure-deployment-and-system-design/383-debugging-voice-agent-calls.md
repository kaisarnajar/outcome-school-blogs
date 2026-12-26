# How do you debug a bad voice agent call with traces and recordings?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 17 min read · [Read original](https://outcomeschool.com/blog/debugging-voice-agent-calls)

## TL;DR
Debug a bad call by first listening to its recording (what the user actually experienced), then opening its trace at the same moment (which step inside the agent caused it). Line both up by call ID and a shared clock, find the first step where a correct input became a wrong output, fix that cause, and save the call as a regression test.

## Key Concepts
- **Voice agent pipeline** — STT (voice to transcript) -> turn detection (user finished?) -> LLM (decides reply, may recommend a tool that our code runs) -> TTS (text to voice).
- **Bad call** — any call with a poor user experience: slow reply ("Hello? Are you there?"), wrong answer, agent talking over the user, not stopping on interruption, strange name/number pronunciation, sudden end. A complaint gives only the symptom.
- **Call recording** — saved audio of the whole call; best in two channels (user on one, agent on the other).
- **Trace** — timeline of every step in the call with start, end, input, output. One call = one trace (unique ID, also stored with the recording).
- **Span** — one step in a trace (one STT step, one LLM request, one TTS step). One user turn = parent span; each step = child span.
- **OpenTelemetry** — open standard for traces and spans, readable by many tools.
- **Time to first token / first audio** — LLM delay to first output piece / TTS delay to first sound.

## How It Works

### Why debugging is hard
- Complaint: "I told the agent my order number, and it told me about some other order." Four possible causes, same symptom: STT heard wrongly; STT right but LLM mixed digits; LLM right but tool returned wrong order; all right but TTS spoke it confusingly.
- A 2-second delay feels very long in conversation. A final chat log hides delays, background noise, and who talked over whom.
- So we need the recording (what the user experienced) and the trace (what happened inside, with time).

### Call recording
- Two channels let us: see simultaneous talking, listen to only the user side (noise, unclear word), measure the silence gap between user stop and agent start.
- Example waveform: user stops at 1.4 s, agent starts at 2.8 s (1.4 s silent wait); user speaks again at 3.6 s while the agent keeps talking until 4.6 s.
- A recording says what happened, not why.

### Trace structure
Like a parcel tracking page: it shows exactly which stop was slow.

```
Trace: call_8f2a
  Turn 3                 12.40s -> 15.90s
    stt                  12.40 -> 13.10   "where is order 4512"
    turn_detection       13.10 -> 13.60   user finished = yes
    llm                  13.60 -> 15.20   first token at 14.90
      tool: get_order    13.95 -> 14.70   order_id = 4512
    tts                  15.20 -> 15.90   first audio at 15.45
```

- The tool span sits inside the LLM span (our code ran the tool during the LLM request).
- User stopped about 13.10 s, first audio 15.45 s: wait of about 2.35 s, mostly LLM plus tool.

### What to save in each span
Every span: any error.
- **STT**: final transcript, confidence score (low = unsure), start/end of user speech.
- **Turn detection**: when it decided the user finished, silence length before deciding.
- **LLM**: full input (system prompt + history), full output, time to first token, input/output token counts.
- **Tool**: name and input, output or error.
- **TTS**: exact text sent, time to first audio.
- **Interruption events**: when the user spoke over the agent, whether and how quickly the agent stopped.
- Each span then shows "what went in" and "what came out".

### Adding tracing in code (OpenTelemetry, Python)
```python
tracer = trace.get_tracer("voice-agent")

def handle_turn(call_id, audio):
    with tracer.start_as_current_span("turn") as turn_span:
        turn_span.set_attribute("call.id", call_id)
        with tracer.start_as_current_span("stt") as span:
            transcript, confidence = speech_to_text(audio)
            span.set_attribute("stt.transcript", transcript)
            span.set_attribute("stt.confidence", confidence)
        with tracer.start_as_current_span("llm") as span:
            reply = run_llm(transcript)
            span.set_attribute("llm.output", reply)
        with tracer.start_as_current_span("tts") as span:
            span.set_attribute("tts.input_text", reply)
            speak(reply)
```
- Turn span stores `call.id` so the trace can be found from the recording.
- Child spans nest automatically inside the turn span; start/end times are recorded automatically by the `with` block.
- Real agents stream (TTS starts before the LLM finishes), but the span idea is the same.

### Lining up recording and trace
- Same **call ID** (open both for the bad call).
- Same **clock**: recording starts at second 0, spans store real clock time (e.g. 10:15:32.40). Save the recording's start clock time and subtract it from every span time, so recording second 12.40 = trace second 12.40.
- If clocks mismatch we look at the wrong part and blame the wrong step.
- Observability tools show the waveform above the spans on one timeline: user stops about 13.1 s, agent speaks about 15.5 s, longest bar between is the LLM span, about half of it the tool call.

### Step-by-step debugging (example)
Complaint: "I said cancel order 4512, and the agent cancelled order 4521."
1. **Find the call** by phone number or complaint time -> call ID.
2. **Listen** to the user channel at the bad moment: user said "four five one two" so the user did not err.
3. **Open the trace** at the same timestamp (search by call ID, go to that turn).
4. **Check each span in order**, comparing input and output:
   - STT: transcript "cancel order 4521" (wrong), low confidence.
   - LLM: input 4521, correctly recommended cancel tool with 4521.
   - Tool: cancelled 4521 as asked.
5. **Find the first span with a wrong output**: STT. Later steps worked correctly on wrong input.
6. **Fix the real cause** (STT digit problem): a better STT model/setting for spoken digits; read back the order number and get confirmation before cancelling.
- Rule: find the first step where a correct input became a wrong output; later steps only carried the mistake forward.
- The chat log alone shows the LLM saying "4521", so we would blame the LLM, change the prompt, and the bug would stay.

### Common bad calls

| Symptom | Check in recording | Trace usually shows |
|---|---|---|
| Slow reply | Long silence after user stops | Long LLM time to first token, slow tool, or slow TTS |
| Wrong answer | What user really said | Wrong STT transcript, or right transcript and wrong LLM reply |
| Cut the user off | Agent starts while user still talks | Turn detection decided too early, often in a short pause |
| Did not stop when interrupted | Both channels have voice at once | No interruption event, or TTS kept playing after it |
| Said a word strangely | How it was pronounced | Exact text sent to TTS (e.g. "Dr." or raw number) |
| Forgot earlier info | User said it clearly earlier | LLM input history lacks that earlier part |
| Call ended suddenly | Where audio stops | Error in a span, or a call-ending tool ran |

- Recording is always the first check (it is what the user heard); the trace names the responsible step.
- Never guess the slow step: read span durations (e.g. suspected LLM, but a database tool took 1.5 s).

### Turning a bad call into a test
- From the recording: cut the user's audio clip for that turn ("cancel order 4512").
- From the trace: take the conversation history the LLM received.
- Write the expected result ("STT must write 4512", "agent must read back the number before cancelling").
- Tests for the example: feed the clip to STT and check the transcript has "4512"; give the history to the LLM and check it reads the number back before recommending cancel.
- Re-run all saved cases whenever STT model, prompt, or turn detection settings change; an old bug fails the test before reaching users.

## Diagram(s)

### Debugging flow
```mermaid
flowchart TD
    A["User complaint"] --> B["Find call ID<br/>phone number or time"]
    B --> C["Listen to recording<br/>at the bad moment"]
    C --> D["Open trace at same timestamp"]
    D --> E["Check spans in order<br/>compare input and output"]
    E --> F{"Output wrong?"}
    F -->|"no"| E
    F -->|"yes"| G["First wrong span = real cause"]
    G --> H["Fix the cause"]
    H --> I["Save as regression test"]
```

### One turn as spans
```mermaid
flowchart TD
    A["Trace: one call"] --> B["Turn 3: parent span"]
    B --> C["stt"]
    B --> D["turn_detection"]
    B --> E["llm"]
    E --> F["tool: get_order"]
    B --> G["tts"]
```

## Trade-offs & Pitfalls
- Chat log alone: hides delays, noise, overlap; misattributes errors to the LLM.
- Mismatched recording/trace clocks make us blame the wrong step.
- Guessing the slow step instead of reading span durations.
- Spans that omit inputs/outputs cannot show "what went in, what came out".
- Fixing the symptom (e.g. editing the prompt) leaves an STT root cause in place.

## FAQ
- **Recording or trace first?** Recording first (what the user heard/said), then the trace at the same moment for the responsible step.
- **Why two channels?** Separate voices show overlap, allow user-only listening, and measure the silence gap.
- **Only the chat log?** No; no delays, noise, or overlap, and it can mislead (STT wrong number, log shows LLM saying it).
- **Clocks mismatch?** Wrong trace part, wrong step blamed; subtract the recording's start clock time from span times.

## Key Takeaways
- Listen to the recording first, then open the trace at the same timestamp.
- Record two channels (user and agent) to see overlap, noise, and silence gaps.
- One call = one trace; one turn = parent span; each step = child span, with inputs, outputs, timings, errors.
- Link recording and trace by call ID and by subtracting the recording start clock time from span times.
- Find the first span where correct input became wrong output; later spans just carry the error.
- Same symptom can come from STT, LLM, tool, or TTS, so never debug from the final chat log alone.
- Read span durations to find slow steps instead of guessing.
- Turn each bad call into a saved test (audio clip + LLM history + expected result) and re-run on every change.
