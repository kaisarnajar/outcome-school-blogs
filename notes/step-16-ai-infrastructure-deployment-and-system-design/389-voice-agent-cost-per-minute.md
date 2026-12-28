# What drives the cost per minute of a voice AI agent?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 17 min read · [Read original](https://outcomeschool.com/blog/voice-agent-cost-per-minute)

## TL;DR
Cost per minute is the sum of five parts on every call: phone line, STT, LLM, TTS, and orchestration/hosting. The LLM part grows with call length because the whole history is resent every turn, so a long call costs more per minute than a short one. Costs are cut part by part (short prompts, caching, VAD, small models, sentence-wise TTS).

## Key Concepts
- **Cost per minute** — total money to run one minute of conversation, including every service, not only the AI model. Businesses compare it with human agents. Example: 10,000 calls/day x 5 min = 50,000 min; saving 1 cent/min saves 500 dollars/day.
- **Telephony provider** — connects our software to the phone network.
- **STT/ASR** — audio to words. **TTS** — text to voice.
- **Turn** — one round: person speaks, agent replies (a few per minute).
- **Input / output tokens** — what we send the LLM / what it writes.
- **Orchestration** — software connecting all parts and running on a server for the whole call.
- **Speech-to-speech model** — one model, audio in and audio out, charged per audio token.
- **Prompt caching** — lower price for an input prefix identical to an earlier request.

## How It Works

### Flow of a call
Person speaks -> phone line -> STT -> LLM (may call tools, e.g. check calendar) -> TTS -> phone line plays audio. Each part is usually a different company with its own billing unit.

### The five costs
1. **Phone line** — monthly fee per number plus per-minute fee for the whole connected call, silence included (20 s of silence is still paid). Some round up to the full minute (2:05 billed as 3 min), others bill per second. International calls and recording add charges. Cheap in a web/mobile app (audio over internet).
2. **STT** — per minute (or second) of audio sent. Agents stream audio for the whole call; a 5-minute call with 2 minutes of speech sends 5 minutes, and many providers bill silence. Cost follows call length, not word count.
3. **LLM** — per token, input and output. The LLM has no memory, so every turn resends: system prompt, tool descriptions (both repeated each turn), growing conversation history, and the new sentence. Cost depends on prompt/tool length, turns per minute, history length, and model price (bigger model, higher per-token price).
4. **TTS** — per character (some per minute of audio). "Your slot is booked." = 20 characters. Longer answers cost more; natural voices cost more per character.
5. **Orchestration and hosting** — receives audio, detects end of speech, calls LLM, runs tools, sends TTS, stops on interruption. Platform: per-minute fee on top. Self-built: server cost; more concurrent calls per server lowers cost per minute. Also recording/transcript storage.

### Worked example (made-up prices, method matters)
Prices: phone USD 0.010/min; STT USD 0.010/min; LLM USD 1 per million input and USD 4 per million output tokens; TTS USD 0.04 per 1,000 characters; orchestration USD 0.010/min.
Call: 4 turns/min; system prompt + tools = 2,200 tokens; each turn adds 100 history tokens; 50 output tokens per reply; 500 spoken characters/min.

**Minute 1:**
- LLM history across turns 0, 100, 200, 300 = 150 average, so each turn sends 2,200 + 150 = 2,350 input tokens; 4 turns = 9,400 tokens = USD 0.0094. Output 4 x 50 = 200 tokens = USD 0.0008. LLM about USD 0.010.
- TTS: 500 chars = half of 1,000 = USD 0.020.

| Part | Charged by | Minute 1 | Minute 10 |
|---|---|---|---|
| Phone line | Minute of call | USD 0.010 | USD 0.010 |
| Speech-to-Text | Minute of audio | USD 0.010 | USD 0.010 |
| LLM | Token | USD 0.010 | USD 0.025 |
| Text-to-Speech | Character spoken | USD 0.020 | USD 0.020 |
| Orchestration and hosting | Minute of call | USD 0.010 | USD 0.010 |
| Total | | USD 0.060 | USD 0.075 |

- TTS is the biggest part here; with a very long system prompt the LLM can be.

### Why longer calls cost more per minute
- By minute 10: 9 x 4 = 36 turns x 100 = 3,600 history tokens. Each turn sends 2,200 + 3,600 + 150 = 5,950 tokens; 4 turns = 23,800 = USD 0.0238, plus USD 0.0008 output = about USD 0.025.
- Minute 10 is about 25% more than minute 1, solely from the LLM. Other parts are time- or speech-based.
- So cost per minute is not fixed; always ask for which call length a quoted figure applies.

### Hidden drivers
- **Silence** — phone and streaming STT bill it; holds and slow call endings cost.
- **Interruptions** — full reply already sent to TTS is paid even if caller heard a few words.
- **Tool calls** — one turn may need 2+ LLM calls, each with full input; tool result also joins history.
- **Calls going nowhere** — wrong numbers, voicemail, early hang-ups; human handoff costs twice (agent plus human).
- **Long answers** — raise TTS, output tokens, history, phone time.

### Speech-to-speech models
- One model replaces STT + LLM + TTS; charged per audio token, with audio input/output tokens usually priced above text.
- History is resent each turn and the same words take more tokens as audio, so cost also grows with call length. Compare both approaches on your real calls.

### Reducing cost
- Shorten system prompt and tool descriptions (cutting 1,000 tokens saves 1,000 per turn of every call).
- Prompt caching for the repeated prefix (prompt, tools, old history).
- Trim or summarize old history on long calls.
- Do not stream silence: use VAD, tuned so sentence starts are not cut.
- Use a smaller LLM for simple tasks (e.g. booking).
- Instruct the agent to keep answers short (saves TTS, tokens, phone).
- Pre-render common phrases ("Hello, thank you for calling the clinic.") once and replay.
- Send TTS sentence by sentence; on interruption stop sending the rest.
- End calls on time (say goodbye, hang up); detect voicemail early.
- Log minutes, tokens, characters per call to find the costliest part first.

## Diagram(s)

### Five cost parts on one call
```mermaid
flowchart TD
    A["Person speaks"] --> B["Phone line<br/>per minute"]
    B --> C["Speech-to-Text<br/>per minute of audio"]
    C --> D["LLM<br/>per input and output token"]
    D --> E["Text-to-Speech<br/>per character"]
    E --> F["Phone line plays audio"]
    G["Orchestration and hosting<br/>per minute or server cost"] -.-> B
    G -.-> D
```

### Why the LLM cost grows with call length
```mermaid
flowchart TD
    A["Each turn resends everything"] --> B["System prompt and tool descriptions"]
    A --> C["Conversation history grows each turn"]
    A --> D["New caller sentence"]
    B --> E["More input tokens per turn"]
    C --> E
    D --> E
    E --> F["Minute 1: USD 0.010 LLM<br/>Minute 10: USD 0.025 LLM"]
```

## Trade-offs & Pitfalls
- A single quoted cost per minute is misleading without call length.
- Silence is billed by phone and streaming STT.
- Interrupted replies still bill if the full text was already sent to TTS.
- Tool calls multiply LLM input costs.
- VAD saves STT cost but must be tuned or it clips sentence starts.
- Speech-to-speech is not automatically cheaper; audio tokens cost more and history still grows.
- Rounding up to full minutes inflates short-call costs.

## FAQ
- **Which part costs most?** Depends; in the example TTS, but long prompts and long calls make the LLM largest.
- **Do we pay for silence?** Yes, phone and most streamed STT; VAD helps.
- **Does prompt caching help?** Yes; the repeated prefix is billed lower.
- **Does an interrupted reply cost?** It can; send to TTS sentence by sentence.

## Key Takeaways
- Five parts: phone line, STT, LLM, TTS, orchestration/hosting, each with its own billing unit.
- Phone and STT bill by time (silence included); TTS by characters spoken; LLM by tokens.
- The LLM resends prompt, tools, and full history each turn, so its cost per minute rises with call length (about 25% more at minute 10 in the example).
- Hidden drivers: silence, interruptions, tool calls, wasted calls, long answers.
- Speech-to-speech uses pricier audio tokens and has the same growing-history problem.
- Biggest levers: short prompts, prompt caching, history summarizing, VAD, right-sized LLM, short answers, cached phrases, sentence-wise TTS.
- Always ask which call length a quoted cost per minute assumes, and measure per-part usage.
