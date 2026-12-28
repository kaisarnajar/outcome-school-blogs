# How does a full-duplex model learn to stay silent?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 17 min read · [Read original](https://outcomeschool.com/blog/silence-in-full-duplex-models)

## TL;DR
A full-duplex model treats silence as something it produces, not something that happens to it. It trains on many hours of two-channel human conversations, predicting its own stream step by step, so it learns to emit silence tokens exactly where a human speaker would have stayed quiet. Balancing silence against speech in the loss is the key difficulty.

## Key Concepts
- **Half-duplex** — one side talks at a time (walkie-talkie); older assistants wait for the user to finish and do not really listen while replying.
- **Full-duplex** — both sides listen and talk at once (phone call); the model can be interrupted, say "mm-hmm" mid-user-speech, and start at a natural moment.
- **VAD (Voice Activity Detector)** — separate component in half-duplex systems that decides if the user is speaking; silence there is just "nothing running".
- **Audio token** — small number describing a tiny slice of sound; a codec converts tokens to waveform and user voice to tokens. Quiet audio has its own tokens.
- **PAD token** — special text token meaning "no word here right now"; emitted by the text stream (Moshi's inner monologue) at every silent step.
- **Masking the loss on the user stream** — model is graded only on its own stream, so it reacts to the user rather than copying it.
- **State token** — explicit label (Listen / Speak / Stop) predicted per audio chunk.

## How It Works
### The problem: a model that never stops running
- Full-duplex models loop many times per second and must output something at every step. Moshi (Kyutai) runs 12.5 steps/s (80 ms each), so 750 steps per minute.
- The question is asked at every step: "Should I be speaking right now?" Often the answer is no, for hundreds of steps in a row during a user's story. Staying silent is therefore a learned skill.

### Silence as an output
- Silence is an output: if the model can generate tokens for "ha", it can generate tokens for "nothing". It is choosing quiet, not switching off.
- Learning to stay silent becomes predicting silence tokens at the right moments, which is plain next-token prediction.

### Two streams
- The model reads the latest piece of the user stream and its own stream, then predicts the next piece of its own stream. No separate "take turn" switch; its stream is sometimes speech, sometimes silence.
- Example: user says "What is the time" in steps 1-4 while model stream is quiet; user goes quiet at step 5 and the model says "It is".

### How training data teaches silence
- Record two people, each on a separate synced channel. Tell the model "you are Person B; predict B's next step", repeated for every step.
- B is mostly quiet while A talks, sometimes says "yeah"/"right", and starts when A finishes. Predicting speech where B was quiet is marked wrong and parameters are updated.
- Moshi uses a multi-stage process; one stage uses the Fisher dataset (real telephone calls, one speaker per channel) showing overlaps, pauses, quiet listening. (Related: Voice Activity Projection learns who speaks next from two-channel audio.)
- Real two-channel data is limited, so teams create synthetic conversations: write dialogue as text, TTS each side, place on separate channels with realistic gaps and overlaps. Moshi uses these in its final stage.

### What is graded
- Loss is on the model's own stream only (user stream masked).
- Silent steps must count in the loss like word steps; otherwise the model would learn only to talk.

### The balance problem
- Silence dominates the data. Risks: **too quiet** (low loss by predicting silence almost always) or **too eager** (over-weighting speech makes it talk over the user).
- Remedies: lower loss weight on silence/PAD tokens; mix styles (long listening vs quick back-and-forth); fine-tune on designed dialogues where the speak moment is clear.

### State tokens
- Some systems predict, per chunk, one of Listen (user still talking), Speak (user finished), Stop (user interrupted, stop now). Train by labeling moments in recordings.
- Pro: decision is visible and controllable. Con: one decision per chunk, fixed labels, poor fit for in-between cases like a quick "mm-hmm" while the other keeps talking.
- Always-generating (silence as a token) handles in-between cases more naturally; state tokens are easier to control. Both are used.

### Pauses, backchannels, noise
1. **Mid-thought pause** ("book a flight to... umm... Delhi"): a VAD sees silence and jumps in. A model trained on real conversations uses sound plus meaning and learns the sentence is incomplete, so it stays silent.
2. **Backchannels** appear on the listener's channel while the speaker continues. The model learns to give a short one and return to silence, and to keep talking when the user says "mm-hmm" during its speech.
3. **Background noise** (dog bark, door): simple systems treat it as an interruption. Fix: add noise to the user channel in training while keeping the model's target output unchanged.

### Evaluation
Full-Duplex-Bench checks: pause handling (how often the model wrongly takes over; lower is better), backchannel (short listening sounds without taking the turn), smooth turn-taking (reply quickly when truly finished), user interruption (stop when cut in on).

| Situation | Wrong | Right |
|---|---|---|
| Long story | Cuts in | Listens, short mm-hmm |
| Pause mid-sentence | Starts replying | Stays silent |
| User finishes question | Silent too long | Starts replying |
| User says "mm-hmm" | Stops talking | Keeps talking |
| User cuts in | Keeps talking | Stops and listens |
| Dog barks | Stops or starts | Ignores it |

## Diagram(s)
### Two streams and training signal
```mermaid
flowchart TD
A["User stream<br/>(input only, loss masked)"] --> C["Model reads both streams<br/>every 80 ms step"]
B["Model stream<br/>(own past output)"] --> C
C --> D["Predict next piece of own stream"]
D --> E{"Speak now?"}
E -->|"yes"| F["Audio and word tokens"]
E -->|"no"| G["Silence tokens and PAD"]
F --> H["Loss vs real Person B channel"]
G --> H
```

## Trade-offs & Pitfalls
- **Works well:** natural mid-sentence pauses (uses meaning, not just loudness), phone-call style talk (matches training data), short backchannels (common in recordings).
- **Fails:** talking over the user (unbalanced training), staying quiet too long (slow feel), unusual speaking styles or rare languages, heavy noise or nearby voices, and limited tricky-case data.
- Silence weighting is a tightrope between too quiet and too eager.

## Key Takeaways
- For a full-duplex model silence is an output (silence tokens, PAD), not an absence.
- It must decide speak-or-not at every step (Moshi: 12.5 times per second).
- Two-channel conversations teach silence; silent steps must be included in the loss, user stream masked.
- Balance silence vs speech weighting to avoid too quiet or too eager.
- State tokens (Listen/Speak/Stop) are more controllable but coarser than silence-as-token.
- A VAD alone cannot judge mid-thought pauses; the model uses sound plus meaning.
- Noise augmentation on the user channel teaches it to ignore random sounds.
