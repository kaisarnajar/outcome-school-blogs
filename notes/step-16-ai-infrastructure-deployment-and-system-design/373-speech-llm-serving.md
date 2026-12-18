# How do you serve a speech LLM with low latency?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 17 min read · [Read original](https://outcomeschool.com/blog/speech-llm-serving)

## TL;DR
Serving a speech LLM with low latency means streaming everything: process the user's voice while they speak, detect the end of turn quickly, start the reply early, send audio in small chunks, and keep the GPU producing audio faster than it is played. The KV cache is reused across turns and interruptions are handled fast. The cost is fewer users per GPU and several quality trade-offs.

## Key Concepts
- **Speech LLM** — model that listens to spoken audio and replies with spoken audio.
- **Cascade** — speech recognition -> text LLM -> text-to-speech, three models in a row.
- **End-to-end speech model** — one model, audio in and audio out. A neural codec (compresses sound into tokens and back) makes audio tokens that the LLM reads/writes like text tokens. Example: Moshi with the Mimi codec, 12.5 frames/s (80 ms per frame).
- **Voice-to-voice latency** — time from the user stopping to the user hearing the first sound of the reply. Human gap is about 200 ms; target is well under 1 s. At 2 s the conversation feels broken.
- **Prefill / decode** — LLM reads all input tokens at once / writes output one token at a time.
- **Streaming encoder** — looks only at the current chunk plus limited past, so it needs no future audio.
- **VAD** — Voice Activity Detection, small model saying speech or silence.
- **Turn detection model** — also uses what and how the user said, not only silence.
- **Full-duplex** — listens and speaks at the same time (Moshi).
- **Time to first audio** — from deciding the turn is over to the first audio chunk ready.
- **RTF (Real-Time Factor)** — time to produce audio / duration of the audio.
- **KV cache** — stored keys and values per token so they are not recomputed.
- **Session affinity (sticky sessions)** — user always reaches the same server.
- **Barge-in** — user interrupts while the assistant is talking.
- **WebSocket / WebRTC** — long-lived two-way connections; TCP vs UDP.
- **Jitter** — variation in packet arrival time.

## How It Works

### Where the waiting time comes from
Naive server does everything in sequence: wait to be sure user stopped -> upload full audio -> tokenize full audio -> prefill -> decode full reply -> convert full reply to audio -> download -> first sound. The user waits for the sum, with the long full-reply decode in the middle, for work that need not finish before they can hear something.

### Streaming the input
- Client sends small chunks (e.g. every 80 ms). Per chunk: encoder/codec makes tokens, LLM runs prefill only on the new tokens and appends.
- When the user stops, only the last small chunk is left; prefill cost is spread over the speaking time.
- Needs a streaming encoder. In a cascade, a streaming ASR gives partial text to the LLM early; the last few words may change, so the LLM re-reads them only if they changed.

### Detecting end of turn
- VAD rule: silence for a fixed time ends the turn. Long silence (1 s) adds delay always; short (200 ms) replies when the user only paused to think.
- Turn detection model: "I want to book a flight to" is unfinished even with a pause; "...to Delhi." is finished. Reply fast when complete, wait longer when not.
- Full-duplex Moshi: models user audio and its own audio as two streams; decides at every frame to speak or stay silent, so no separate end-of-turn step. Paper: theoretical latency 160 ms (80 ms Mimi frame + 80 ms acoustic delay), about 200 ms in practice on an L4 GPU.

### First audio out fast
- Cascade: LLM streams text; as soon as the first words/short phrase are ready, send to streaming TTS, send first audio immediately.
- End-to-end: LLM emits audio tokens; codec decoder turns every few tokens into a short sound piece, sent at once.
- Time to first audio depends on the last prefill chunk, tokens needed before first sound, and codec decoder/TTS time for the first chunk. Keep the first chunk small, later chunks larger.

### Staying faster than real time
- If 80 ms of audio is followed by the next 80 ms arriving 120 ms later, there is a 40 ms gap. Server must produce audio faster than it plays.

$$
\text{RTF} = \frac{\text{time taken to produce the audio}}{\text{duration of the audio}}
$$

| RTF | Meaning |
|---|---|
| 0.5 | 1 s audio in 0.5 s, good |
| 1.0 | just in time, any small delay causes a gap |
| above 1.0 | repeated gaps |

- Moshi at 12.5 frames/s must produce each frame's tokens in under 80 ms, for every user on the GPU, always. In a cascade the TTS must be faster than real time and the LLM must write text faster than it is spoken.
- Speculative decoding (guess several speech tokens, verify in one pass) helps produce more audio per step; see the separate blog.
- Batching: text servers maximize batch size, but a bigger batch slows every decode step. For text that only slows text; for voice it means a gap. So a speech server:
  - limits batch size so each decode step stays under the frame time;
  - prioritizes decode over new prefill and splits large prefills into small pieces, so a new user does not cause gaps for current ones;
  - often uses quantization (fewer bits per weight, less memory read per step, faster).

### Reusing the conversation with the KV cache
Without it, turn 10 re-prefills turns 1 to 9, and audio has many tokens, so latency grows each turn. Keep the session's KV cache alive between turns; prefill only new audio. This needs session affinity (cache is in one server's GPU memory), which comes naturally from one long-lived call connection. Free the cache when the session ends or idles long.

### Handling interruptions (barge-in)
1. Stop playback on the user's device.
2. Stop decode of the old reply on the GPU.
3. Remove the unheard part of the reply from history and KV cache, so the LLM does not believe it said it.
4. Start streaming the new user audio.
Full-duplex models handle this more naturally since they keep listening while speaking.

### Network
- Plain HTTP (one request, one response) does not fit two-way continuous audio.
- **WebSocket**: one open connection, both sides send chunks any time; TCP, so a lost packet delays later audio.
- **WebRTC**: built for real-time voice/video; UDP, can skip lost or late packets to keep voice flowing on bad networks.
- Also: servers in regions close to users; ASR, LLM and TTS in the same data center, often the same machine; small client jitter buffer (big buffer adds delay).

## Diagram(s)

### Latency-optimized streaming pipeline
```mermaid
flowchart TD
    A["User is speaking"] --> B["Audio chunks stream to server"]
    B --> C["Encoder and prefill on each chunk"]
    C --> D["User stops speaking"]
    D --> E["Turn detection decides quickly"]
    E --> F["Prefill on last small chunk"]
    F --> G["Decode first few tokens"]
    G --> H["Short audio chunk"]
    H --> I["User hears first sound"]
    I --> J["Rest of audio keeps streaming"]
```

### Handling barge-in
```mermaid
sequenceDiagram
    participant U as User device
    participant S as Server GPU
    S->>U: Streaming reply audio
    U->>S: User starts speaking
    S->>U: Stop playback
    S->>S: Stop old decode
    S->>S: Drop unheard reply from history and KV cache
    U->>S: Stream new audio chunks
```

## Trade-offs & Pitfalls
- **Fewer users per GPU** — small batch keeps steps fast but raises cost per user.
- **Turn detection mistakes** — fast detector replies when the user only paused; slow one makes replies feel late.
- **Small chunks vs quality** — tiny chunks cut time to first audio but add overhead and can hurt sound at chunk edges.
- **Quantization vs quality** — too few bits reduces reply quality.
- **KV cache memory** — keeping every session's cache speeds turns but uses GPU memory that could serve more users.
- Choose by use case: customer support voice agent accepts higher cost per user to feel natural; a big free service accepts a bit more latency to fit more users per GPU.

## FAQ
- Full-duplex needs separate turn detection? -> No, it decides each frame whether to speak or stay silent.
- Why not large batches? -> Bigger batches slow each decode step, which causes voice gaps; so limit batch size and serve fewer users per GPU.
- Needed RTF? -> Below 1.0, lower is better.
- Why sticky sessions? -> The KV cache lives in one server's GPU memory; then each turn prefills only new audio.

## Key Takeaways
- Stream input, output and network so long steps overlap with speaking and listening.
- Target voice-to-voice latency well under 1 s (human gap is about 200 ms).
- Streaming encoder plus per-chunk prefill removes most prefill wait at end of turn.
- Turn detection model beats plain silence thresholds; full-duplex models skip the step.
- Keep RTF below 1.0: limit batch size, prioritize decode, chunk prefill, quantize.
- Keep the KV cache alive per session with sticky sessions; drop unheard text on barge-in.
- WebRTC (UDP) tolerates loss better than WebSocket (TCP); co-locate models near users.
- Every latency gain costs something: GPU density, accuracy or memory.
