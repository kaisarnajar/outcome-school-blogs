# How does the Token-and-Duration Transducer (TDT) speed up speech recognition?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/token-and-duration-transducer-tdt)

## TL;DR
TDT is a Transducer that predicts two things at every step: the next token (or blank) and a duration, meaning how many audio frames to jump ahead. Since most frames produce no token, skipping several frames at once cuts decoding steps sharply (up to 2.82x faster in the paper) with similar or better accuracy. Only the joint network changes: it gets a second output head.

## Key Concepts
- **Frame** — tiny time slice of audio (e.g. 10 ms pieces merged 8 at a time into 80 ms frames; 10 s gives about 125 frames, about 12.5 per second).
- **Token** — small piece of text (a word or word part). Speech has about 2 to 4 tokens per second, so most frames yield no token.
- **Transducer (RNN-T)** — reads frames start to end and at each step writes a token or moves on. Named for its first RNN-based version; parts are now often Conformer.
- **Encoder** — turns frames into numbers. **Prediction network** — reads the tokens written so far. **Joint network** — combines current frame and text to decide the output.
- **Blank** — special symbol meaning "nothing to write, move on".
- **Duration** — number of frames to jump after this step, from a small fixed list chosen before training (e.g. 0, 1, 2, 3, 4).
- **TDT** — Token-and-Duration Transducer, from NVIDIA researchers (paper "Efficient Sequence Transduction by Jointly Predicting Tokens and Durations", ICML 2023); used in Parakeet-TDT models in NeMo.
- **Greedy decoding** — pick the most likely token and duration at each step.

## How It Works

### Normal Transducer rule
- Real token: write it, stay on the same frame (one frame can hold more than one token).
- Blank: write nothing, move exactly 1 frame.
- Example, 6 frames, word "cat": blank, blank, "cat", blank, blank, blank, blank = 7 decisions (6 blank) for one token.

### The problem: too many steps
- Steps run strictly one after another (the joint network each time; the prediction network also reruns after each real token).
- Steps = frames + tokens. 10 s, 125 frames, 30 tokens: 155 steps, of which 125 are blank (about 80% wasted).
- The encoder is parallel and fast; the sequential loop is the slow part and grows with audio length.

### TDT idea
- Each step predicts token and duration. Normal: blank always jumps 1, token jumps 0. TDT learns the jump size.
- Blank must jump at least 1 frame, otherwise it would stay on the same frame forever. A real token may jump 0 so two tokens can come from one frame.
- Architecture: encoder and prediction network unchanged; the joint network has two heads on the same input (current frame plus current text):
  - Token head: probabilities over tokens plus blank.
  - Duration head: probabilities over the duration list.
- The heads are independently normalized (each sums to 1 separately). Little extra cost per step.

### Decoding, step by step (same 6 frames, "cat")
1. Frame 1: blank, jump 2, go to frame 3.
2. Frame 3: "cat", jump 3, go to frame 6.
3. Frame 6: blank, jump 1, end.

Only 3 decisions versus 7.

```
t = 0
tokens = []
while t < num_frames:
    token, duration = joint(encoder_out[t], prediction(tokens))
    if token != BLANK:
        tokens.append(token)
    if token == BLANK and duration == 0:
        duration = 1
    t = t + duration
```
- `t = t + duration` is where the speed comes from (normal: +1 for blank, +0 for token). Real code also caps tokens per frame to avoid loops.
- Toy estimate for 125 frames and 30 tokens (token jumps 1, blank jumps 4): 30 token steps plus 24 blanks (24 x 4 = 96 >= 95) = 54 steps instead of 155. Real numbers depend on audio and predictions; the paper reports up to 2.82x faster inference.

### Training
- Data has only audio and text, with no per-token frame alignment, so durations are not labeled.
- Normal Transducer loss: a grid of frames versus tokens written; sum the probability of every valid path, maximize it, computed efficiently with the forward-backward algorithm.
- TDT changes the moves: blank goes right by 1 to 4 frames; a real token goes 1 token up and right by 0 to 4 frames.
- Example paths for "cat" over 6 frames: (blank 2, "cat" 3, blank 1) and (blank 4, "cat" 0, blank 2). Both count.
- Move probability = token probability x duration probability; path probability = product of its moves. The loss sums over all valid paths and jump sizes, so the model discovers durations on its own.

### Normal Transducer vs TDT
| Point | Normal Transducer | TDT |
|---|---|---|
| Output per step | Token or blank | Token or blank, plus duration |
| Jump after blank | Always 1 | Predicted, at least 1 |
| Jump after real token | Always 0 | Predicted, 0 or more |
| Joint network heads | One | Two (token, duration) |
| Decoding steps | Frames plus tokens | Fewer, frames skipped |
| Loss | Transducer loss | Transducer loss extended with jumps |

## Diagram(s)

### One TDT step
```mermaid
flowchart TD
    A["Audio frame t"] --> B["Encoder"]
    C["Tokens written so far"] --> D["Prediction network"]
    B --> E["Joint network"]
    D --> E
    E --> F["Token head<br/>token or blank"]
    E --> G["Duration head<br/>frames to jump"]
    F --> H["Write token if not blank"]
    G --> I["t = t + duration"]
    H --> I
```

### Decoding "cat" over 6 frames
```mermaid
flowchart LR
    A["Frame 1<br/>blank, jump 2"] --> B["Frame 3<br/>cat, jump 3"]
    B --> C["Frame 6<br/>blank, jump 1"]
    C --> D["End"]
```

## Trade-offs & Pitfalls
Works well:
- Long audio with many blank stretches (pauses, mid-sound).
- Bulk transcription and low cost per hour of audio.
- Same encoder and prediction network, so it drops into existing Transducer systems.
- Speedups also shown on speech translation and spoken intent detection.

Limits:
- Maximum jump equals the largest listed duration (e.g. 4), so long silences still need several steps.
- Too large a predicted jump can skip a frame containing a token, so it is missed.
- The loop is still sequential: faster, not fully parallel.
- The duration list is fixed before training; a small maximum gives less speedup.

## FAQ
- **RNN-T same as Transducer?** Yes; TDT is a Transducer that also predicts jump length.
- **Why must blank jump at least 1?** To avoid getting stuck on a frame; tokens may jump 0.
- **Does TDT change the encoder?** No; only a second joint-network head.
- **How much faster?** Up to 2.82x on speech recognition with similar or better accuracy.
- **Who made it?** NVIDIA researchers, ICML 2023; used in Parakeet-TDT (NeMo).

## Key Takeaways
- Frames greatly outnumber tokens, so a normal Transducer wastes most steps on blank.
- Normal steps = frames + tokens; TDT skips frames and needs far fewer.
- TDT adds a duration head to the joint network, with independently normalized token and duration probabilities.
- Blank must jump at least 1 frame; a real token may jump 0.
- Training sums over all paths with all jump sizes, learning durations from only audio and text.
- Up to 2.82x faster inference with similar or better accuracy, at little extra per-step cost.
- Limits: capped jump size, risk of skipping tokens, still sequential, fixed duration list.
