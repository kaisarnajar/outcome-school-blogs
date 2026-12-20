# What metrics matter for a production voice agent?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 17 min read · [Read original](https://outcomeschool.com/blog/voice-agent-metrics)

## TL;DR
A production voice agent must be measured across layers: speed, hearing, turn-taking, answer and voice quality, business outcome, plus reliability and cost. One number is never enough, because the agent can look good on one metric and still fail the caller. Log every turn, compute turn-level and call-level metrics, use percentiles for latency, and read related metrics together.

## Key Concepts
- **Voice agent pipeline** — STT/ASR (speech to text) -> LLM (decides reply, may recommend a tool that our code runs) -> TTS (text to speech).
- **Metric** — a number tracked repeatedly to know how well something works.
- **Response latency** — time from the user stopping speaking to hearing the first sound of the reply (also voice-to-voice or end-to-end latency).
- **Percentile (p50, p90, p95, p99)** — value at or below which that share of turns fall.
- **WER** — Word Error Rate: (S + D + I) / N.
- **Barge-in** — the user interrupting the agent.
- **Containment vs task completion** — handled without a human vs caller actually got the work done.
- **MOS** — Mean Opinion Score, human ratings of audio on 1 to 5.

## How It Works

### Why one number is not enough
"10,000 calls handled" does not say whether replies were fast, words were heard correctly, interruptions were handled, answers were correct, or callers finished their work. Each layer can fail alone, so metrics are grouped by layer; the first four describe agent behavior, the last whether it helped. Reliability and cost are tracked alongside. Demos in quiet rooms hide the production reality: accents, noisy streets, weak networks, unplanned questions.

### Latency metrics
- Human gaps between speakers are often around 200 ms (study across 10 languages). At 2 to 3 seconds callers repeat themselves or think the line dropped.
- Response latency is a sum of steps; also track each:
  - **End-of-turn delay** — wait before deciding the user is done.
  - **STT latency** — time to final text.
  - **LLM TTFT** — time to first token.
  - **TTS TTFB** — time to first audio chunk.
  - **Tool call latency** — e.g. a database lookup.
- When total latency rises, step timings show which step is slow. (The blog refers to a separate latency-budget blog.)

### Percentiles instead of average
- 10 turns (ms): 600, 650, 700, 700, 750, 800, 850, 900, 1000, 3000. Average = 995 ms looks fine but hides the 3-second caller.
- p50 = 750 ms (normal experience); p90 = 1000 ms; p99 = 3000 ms (catches the slow caller).
- Nearest-rank method: sort, take position `ceil(p/100 * count)`; for p90 that is position 9 = 1000.
- At production volume, 1% slow turns is many unhappy callers. Watch p50 for typical, p95/p99 for worst.

### Speech recognition metrics
Wrong words in means the LLM answers the wrong question.

$$
\text{WER} = \frac{S + D + I}{N}
$$

S = substitutions, D = deletions, I = insertions, N = words in the reference (what the user actually said, vs the STT hypothesis).

- Example: "I want to book a table for four people tonight" heard as "I want to look a table for people tonight". book to look = 1 S, "four" missing = 1 D, 0 I. WER = (1 + 1 + 0) / 10 = 0.2 = 20%. Lower is better.
- Needs human-written correct text on a sample of calls.
- WER treats all words equally, but losing "four" matters more than losing "a". So also track:
  - **Entity accuracy** — names, phone numbers, dates, order IDs, amounts.
  - **Keyword accuracy** — domain words (product or medicine names).
- Measure WER per group (accents, noisy places); an overall WER can hide a struggling group.

### Turn-taking and interruption metrics
- **Early cut-off rate** — agent speaks while user was only pausing (e.g. "My number is 98765..." then pause).
- **False interruption rate** — agent stops for a non-interruption (cough, short "okay", background noise).
- **Barge-in stop time** — how long the agent takes to stop after a real interruption.
- **Dead air** — long mutual silence, often a slow step.
- Trade-off: waiting longer lowers early cut-offs but raises response latency; watch together and balance for the use case.

### Answer quality metrics
- **Answer accuracy** — reply matches business data and rules.
- **Hallucination rate** — untrue statements (wrong price or opening time).
- **Tool call success rate** — correct tool, correct input, runs without error.
- **Instruction following** — obeys rules (no medical advice, confirm booking before saving).
- Mostly no simple formula: review sampled calls by people or an LLM-as-a-judge grading transcripts against a checklist. Run a fixed set of test conversations on every prompt or model change to catch regressions before callers do.

### Voice quality metrics
- **MOS** — humans rate 1 to 5 (5 best); average is the MOS. Costly, so run on samples and on every new voice or TTS model before switching.
- **Pronunciation errors** — names, brands, numbers, addresses said wrongly.
- **Audio problems** — gaps, clicks, cuts.

### Business outcome metrics
- **Task completion rate** — calls where work got done.
- **Containment rate** — calls handled without transfer.
- **Transfer rate** — calls transferred to a human.
- **Abandonment rate** — caller hung up before work done.
- **AHT** — average handle time.
- **CSAT** — satisfaction, usually from a short survey.
- **Repeat call rate** — same caller calls back soon for the same problem.

Example (1,000 calls): 700 done by agent, 200 transferred, 100 hung up early.

| Metric | Calculation | Value |
|---|---|---|
| Containment | 800 / 1000 (not transferred) | 80% |
| Task completion | 700 / 1000 | 70% |

Containment alone overstates quality: a frustrated hang-up still counts as "contained". Short AHT is not always good (solved quickly vs caller gave up), so read it with task completion.

### Reliability and cost metrics
- Reliability: **call success rate** (no technical failure), **error rate per service** (STT, LLM, TTS errors or timeouts), **fallback rate** (switching to backup or saying "Sorry, I am having trouble").
- Cost: **cost per minute** (phone line + STT + LLM + TTS), **cost per completed task** (total cost / completed calls).
- Example: agent A costs USD 50 per 1,000 calls, completes 500 = USD 0.10 per completed task. Agent B costs USD 70, completes 900 = about USD 0.078. B costs more per call but less per completed task.

### How we collect metrics
Log every turn: step timestamps, audio, STT text, LLM reply, tool calls, errors. Example log has `user_stopped_at_ms` 15200, `stt_final_at_ms` 15450, `llm_first_token_at_ms` 15800, `tts_first_audio_at_ms` 15950. Response latency before network = 15950 - 15200 = 750 ms; LLM TTFT after STT = 15800 - 15450 = 350 ms.

1. Compute turn-level metrics (latency, interruptions, WER on reviewed samples).
2. Compute call-level metrics (task completion, transfer, abandonment).
3. Dashboard, broken down by time of day, caller group, prompt or model version.
4. Alerts when p95 latency or error rate crosses a limit.
5. Open the exact calls behind a bad metric, listen, find the cause.

## Diagrams

### Metric layers
```mermaid
flowchart TD
    A["Layer 1: Speed<br/>How fast does it reply?"] --> B["Layer 2: Hearing<br/>Words heard correctly?"]
    B --> C["Layer 3: Turn-taking<br/>When to speak and stop?"]
    C --> D["Layer 4: Answer and Voice<br/>Reply right and clear?"]
    D --> E["Layer 5: Outcome<br/>Caller got the work done?"]
```

### Where response latency comes from
```mermaid
flowchart TD
    A["User stops speaking"] --> B["End-of-turn detection"]
    B --> C["STT gives final text"]
    C --> D["LLM first token (TTFT)"]
    D --> E["TTS first audio chunk (TTFB)"]
    E --> F["Audio travels over network"]
    F --> G["User hears first sound"]
```

## Trade-offs & Pitfalls
- Averages hide slow turns; use percentiles.
- Overall WER can hide struggling caller groups; WER treats all words equally.
- Longer end-of-turn wait reduces early cut-offs but increases latency.
- Containment rate overstates success; short handle time may mean give-ups.
- MOS and answer-quality review need humans or an LLM judge, so run on samples.
- Cost per call can mislead; cost per completed task is the better measure.

## FAQ
- **How fast should it reply?** Near human pace (around 200 ms gaps); 2 to 3 seconds makes callers repeat themselves.
- **Containment vs task completion?** Containment = no transfer; completion = work actually done. Frustrated hang-ups count as contained.
- **Is shorter AHT always better?** No; read with task completion.
- **Why cost per completed task?** It shows what is paid per caller who got their work done; a pricier agent can be cheaper per completed task.

## Key Takeaways
- Measure by layer: speed, hearing, turn-taking, answer and voice quality, outcome, reliability, cost; one number is never enough.
- Response latency is the sum of end-of-turn, STT, LLM TTFT, TTS TTFB and network; track each step to find the slow one.
- Use p50 for typical and p95/p99 for worst experience, not the average.
- WER = (S + D + I) / N; add entity and keyword accuracy and slice by caller group.
- Tune turn-taking metrics jointly: early cut-off, false interruption, barge-in stop time, dead air.
- Containment can look good while task completion is lower; pair AHT with task completion.
- Judge cost by cost per completed task, not per call.
- Log every turn, compute turn- and call-level metrics, dashboard by segment, and alert on p95 and error rate.
