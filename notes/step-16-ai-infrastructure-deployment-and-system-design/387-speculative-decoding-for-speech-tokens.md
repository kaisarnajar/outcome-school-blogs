# How does speculative decoding speed up speech token generation?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 14 min read · [Read original](https://outcomeschool.com/blog/speculative-decoding-for-speech-tokens)

## TL;DR
Speculative decoding lets a small, fast draft model guess several next speech tokens, then the big main model checks all of them in one pass and keeps the correct ones. Speech has many near-equally-good tokens, so the strict check rejects too much; a tolerance rule (accept if in the main model's top few) fixes this at a small fidelity cost. Draft heads can replace the separate draft model.

## Key Concepts
- **Speech codec (audio tokenizer)** — converts sound into numbers; each **speech token** is a slice of sound, often a few tens of ms. The codec decoder converts tokens back to audio.
- **Draft model** — small, fast model that guesses.
- **Main (target) model** — big, accurate model that verifies; final tokens are always approved by it.
- **Tolerance rule** — accept a draft token if the main model gives it reasonably high chance, e.g. top 3.
- **Draft heads** — small extra layers on the main model, each guessing a token further ahead (from Medusa).
- **VADUSA** — draft heads for a VALL-E style TTS model plus tolerance rule.
- **SSD (Speech Speculative Decoding)** — adds a tolerance factor to the acceptance check.

## How It Works

### Why speech generation is slow
- Tokens are predicted one at a time, each needing a full model pass.
- Speech needs many tokens: at 50 tokens/s, 10 s of speech = 500 tokens vs about 25 to 30 text tokens for the same sentence. Exact count depends on the codec (some are fewer per second, some more due to several token layers per slice).
- With one request at a time, each pass is slow mostly from loading huge weights from memory, not math. So checking 5 tokens in one pass costs about the same as producing 1. Speculative decoding exploits this.

### Speculative decoding step by step
Analogy: a junior writes the next lines quickly; a senior reads them all at once, approves up to the first mistake, fixes it, and the junior continues.

Example: tokens so far 412, 87, 903.
1. Draft model guesses next 4: 15, 220, 64, 731.
2. Main model runs one pass over old plus guessed tokens, giving its own prediction at each of the 4 positions.
3. Compare left to right:

| Position | Draft guess | Main model says | Result |
|---|---|---|---|
| 1 | 15 | 15 | Accept |
| 2 | 220 | 220 | Accept |
| 3 | 64 | 64 | Accept |
| 4 | 731 | 58 | Reject |

4. Keep first 3, replace position 4 with main's token 58 (any later guesses are discarded since they built on the wrong one). Result: 4 new tokens (15, 220, 64, 58) in one big-model pass instead of 4. The draft ran 4 passes, but it is small so they cost much less.
5. Repeat from the new position.

Quality comes from the main model, speed from the draft model. With randomness in sampling, the standard rule accepts a guess with a probability depending on main-model chance vs draft-model chance, designed so output follows exactly what the main model alone would produce.

### Why the normal rule struggles with speech
- Text: next token often easy (after "The cat sat on the", "mat"), so models agree.
- Speech: same word can be spoken many slightly different ways (pitch, length, softness), all sounding fine, so the main model spreads probability over many tokens.
- Example at position 4: 58 = 22%, 731 = 20%, 140 = 18%, 902 = 15%, others 25%. 731 is nearly as good as 58 but is rejected by exact match; under the probability rule it is accepted only part of the time since the two models rarely spread probability the same way.
- Frequent rejection means few accepted tokens per pass and small speedup.

### Tolerance rule
- Accept a draft token if it is in the main model's top few (e.g. top 3). Using the table: 58 accept, 731 accept, 902 reject. In the example, 731 would now be accepted, so all 4 guesses are kept.
- More accepted tokens per pass means faster generation.
- Trade-off: strict rule gives exactly the main model's output; tolerance does not, but the extra good tokens usually sound almost the same.
- VADUSA and SSD use relaxed acceptance for one-token-at-a-time TTS. SSD applied to CosyVoice 2 reports about 1.4x faster generation with quality and naturalness close to normal decoding.
- Too loose accepts poor tokens and loses quality, so tune carefully.

### Draft heads vs separate draft model
A separate model costs extra memory and needs training to mimic the big one. Draft heads attach to the main model: the main model predicts the next token as usual, head 1 guesses 2 positions ahead, head 2 guesses 3 ahead, and so on. Guesses are nearly free since the main model already runs. Verification and tolerance rule are the same.

| Point | Separate draft model | Draft heads |
|---|---|---|
| Extra memory | A whole second model | A few small layers |
| Training | Train a separate small model | Train mainly the small heads |
| Guesses come from | The small model | The main model itself |

## Diagram(s)

### Speculative decoding loop
```mermaid
flowchart TD
    A["Draft model guesses next 4 tokens"] --> B["Main model checks all 4 in one pass"]
    B --> C["Tolerance rule or strict rule"]
    C --> D["Keep correct guesses<br/>fix first wrong one"]
    D --> E["Repeat from new position"]
    E --> A
```

### Draft heads variant
```mermaid
flowchart TD
    H1["Main model + draft heads<br/>predict next token and guesses"] --> H2["Main model verifies guesses in one pass"]
    H2 --> H3["Tolerance rule keeps the good guesses"]
```

## Trade-offs & Pitfalls
Works well when:
- Output is long (speech is a good fit).
- Guesses are often accepted.
- Low waiting time matters, such as voice assistants that must produce speech faster than it plays.

Does not help much when:
- Draft guesses are often wrong (falls back to about one token per pass).
- Tolerance too strict (few accepted) or too loose (quality loss).
- Separate draft model is not much faster than the main model.
- GPU is busy serving many users, so verifying extra tokens is no longer almost free.

## FAQ
- Changes the output? -> Strict rule: no. Tolerance rule: yes slightly, but tokens sound nearly the same.
- How much faster? -> Depends on acceptance; SSD on CosyVoice 2 about 1.4x.
- VADUSA? -> Medusa-style draft heads on a VALL-E style TTS model plus tolerance rule.
- Why not loosest tolerance? -> Poor tokens accepted, quality drops; too strict gives little speedup.

## Key Takeaways
- Speech needs many tokens per second, so one-token-at-a-time decoding is slow.
- Single-request passes are memory-bound, so verifying several tokens costs about as much as one.
- Draft guesses, main model verifies in one pass; the first wrong guess is replaced and the rest discarded.
- Strict acceptance suits text but rejects too much for speech, where many tokens sound right.
- A tolerance rule (e.g. top 3) raises acceptance; SSD reports about 1.4x speedup.
- Tolerance trades exact fidelity for speed and must be tuned.
- Draft heads (Medusa, VADUSA) avoid a second model and its memory and training cost.
- Gains shrink when the GPU is already busy with many users.
