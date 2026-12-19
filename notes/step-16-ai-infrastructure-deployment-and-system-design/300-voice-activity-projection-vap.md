# How does Voice Activity Projection (VAP) predict who speaks next?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 19 min read · [Read original](https://outcomeschool.com/blog/voice-activity-projection-vap)

## TL;DR
Voice Activity Projection (VAP) listens to both speakers of a two-person conversation and, at every 20 ms frame, predicts who will be speaking during the next 2 seconds as a probability over 256 discrete future patterns. It is trained self-supervised from recordings (no human labels). Summing probabilities of grouped states gives decisions like shift vs hold or backchannel, so a voice AI knows when to talk and when to stay quiet.

## Key Concepts
- **Turn-taking** — switching between speaking and listening. Human gaps are often about 200 ms, so humans predict the end of a turn rather than wait for it.
- **Voice activity** — whether a person is speaking at a moment; **projection** — looking forward.
- **Bins** — 4 unequal future windows per speaker.
- **State** — one of 256 patterns of the 8 bins (numbered 0 to 255).
- **CPC encoder** — pretrained Contrastive Predictive Coding speech model that turns audio into frames.
- **Cross-attention** — lets each speaker's information look at the other's.
- **Self-supervised learning** — the training data supplies its own answers.
- **Shift / hold** — turn moves to B / A resumes after a pause.
- **Backchannel** — short "uh-huh", "yeah", "mm-hmm" showing listening without taking the turn.
- **Prosody** — pitch, rhythm, loudness.
- **Zero-shot** — answering shift/hold without training on that question.

## How It Works

### Why silence is not enough
A voice AI must decide: has the user finished or is breathing? Should I talk? Does "uh-huh" mean stop or just listening? Mistakes either cut the user off or feel broken. A silence timer (e.g. 700 ms) cannot distinguish "to... um... Delhi" (thinking) from "to Delhi" (done), since pauses can be equal. Short timer interrupts thinkers; long timer is always slow. Humans use many clues: the words ("to Delhi" complete, "to..." not), tone (pitch drops at the end), speed (slow down at the end), and the listener's sounds.

### What VAP is
Introduced by Erik Ekstedt and Gabriel Skantze (KTH, Sweden), "Voice Activity Projection: Self-supervised Learning of Turn-taking Events" (2022). It asks the general question "in the next 2 seconds, who will talk and when?" and derives specific answers (will the turn shift? is it a short "uh-huh"?).

### Describing the future: bins

| Bin | Range from now | Length |
|---|---|---|
| 1 | 0-200 ms | 200 ms |
| 2 | 200-600 ms | 400 ms |
| 3 | 600-1200 ms | 600 ms |
| 4 | 1200-2000 ms | 800 ms |

Total 2000 ms. Near future gets fine detail (matters most, easier to predict), far future rough, like a weather forecast. Each bin per speaker is 1 if the speaker talks during most of it, else 0. Example: A = [1,0,0,0], B = [0,0,1,1] means A is finishing and B takes over after a bit more than half a second.

### 256 futures
2 speakers x 4 bins = 8 bins, each 0/1:

$$
2^8 = 256
$$

Each pattern is a state 0 to 255, so exact audio prediction becomes 256-way classification (like cat/dog with 256 options). Reading A's bins then B's as a binary number: 10000011 = 131. Bit order may differ in real code. The model outputs a probability for every state (e.g. 60% state 131, 25% A keeps talking, rest spread), expressing uncertainty.

### Model architecture
Commonly uses stereo audio, one channel per speaker, so it knows who makes which sound even during overlap.
1. CPC encoder per speaker: 50 frames per second, 20 ms each.
2. Per-speaker Transformer over past frames (tone, rhythm).
3. Cross-attention Transformer combining A and B (turn-taking is about how two people behave together).
4. Output: 256 probabilities every frame.

It only uses past and present audio, so it runs live and updates 50 times per second.

### Training without labels
Recordings already show what happened in the next 2 seconds.
1. Find when each speaker talked (word timings from a transcript, or voice activity detection per channel).
2. At each frame, fill the 8 bins from the next 2 seconds, giving the correct state.
3. Feed audio only up to that frame and predict the state.
4. Compare with the answer and update parameters to raise the correct state's probability.

Original model: English telephone conversations from the Switchboard dataset. No human marks turn shifts, so it is cheap to scale.

### From predictions to decisions
Group states and sum probabilities. After A goes quiet:
- Shift-like states (B active soon, A quiet): P(shift) = sum of their probabilities.
- Hold-like states (A active again, B quiet): P(hold) = sum of theirs.

Clearly larger P(shift) means the AI can talk; larger P(hold) means keep listening. This is zero-shot since training only predicted the future. Backchannel: B briefly active then quiet while A continues, so A need not stop. Early shift: probability of shift states rises while A is still talking, letting the AI prepare a reply.

### Worked example
User (A): "I want to book a flight to... um..."
1. Speaking: probability on A-active states; AI listens.
2. Quiet after "um": hears the "um" and flat tone, so P(hold) high; AI stays quiet (a timer would start counting).
3. User continues "...Delhi", pitch drops, slows.
4. Quiet again: P(shift) high; AI says "Sure, which date do you want to travel?"
Later, user says "okay" softly while AI talks: short A activity then quiet = backchannel, so AI keeps talking.

## Diagram(s)

### VAP architecture
```mermaid
flowchart TD
    A["Speaker A audio"] --> C1["CPC encoder"]
    B["Speaker B audio"] --> C2["CPC encoder"]
    C1 --> T1["Transformer (A)"]
    C2 --> T2["Transformer (B)"]
    T1 --> X["Cross-attention Transformer"]
    T2 --> X
    X --> O["Probability for each of 256 states"]
```

### From states to a decision
```mermaid
flowchart TD
    A["256 state probabilities"] --> B["Sum shift-like states"]
    A --> C["Sum hold-like states"]
    B --> D{"P(shift) clearly bigger?"}
    C --> D
    D -->|"yes"| E["Voice AI speaks"]
    D -->|"no, P(hold) bigger"| F["Voice AI keeps listening"]
```

## Trade-offs & Pitfalls
Strengths: self-supervised; continuous (50 predictions per second, not only after silence); general (shift, hold, backchannel, early shift); uses prosody directly from audio, no transcript needed (later work found prosody helps); light enough for real time even on a CPU (Koji Inoue and others), and trained on English, Japanese and Mandarin.

Weaknesses:
- Needs separate channels per speaker (fine in a voice AI, which has its own voice and the mic; a single room recording needs separation first).
- Built for two people; group (three-speaker) versions are being researched.
- Learns habits of its data (English phone calls); other languages and cultures differ, so train on matching data.
- Only 2 seconds ahead; does not plan the conversation.
- Predicts, does not decide: rules on top are needed (e.g. speak when P(shift) exceeds a level).

## Key Takeaways
- VAP predicts each speaker's voice activity over the next 2 seconds, not just "is the turn over?".
- Future = 2 speakers x 4 bins (200/400/600/800 ms) = 256 states.
- Architecture: CPC encoder, per-speaker Transformers, cross-attention, 256-way output at 50 Hz.
- Self-supervised: labels come from the recording itself.
- Shift/hold and backchannel are obtained zero-shot by summing grouped state probabilities.
- It distinguishes thinking pauses from finished turns using tone and context, unlike a silence timer.
- Limits: two speakers, separate channels, data-dependent, short horizon, needs decision rules.
