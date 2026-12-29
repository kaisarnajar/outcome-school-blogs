# How does preference optimization (DPO) fix TTS mistakes?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/dpo-for-tts)

## TL;DR
DPO (Direct Preference Optimization) shows a TTS model two clips for the same text, a good one and a bad one, and trains it to make the good clip more likely and the bad one less likely. Pairs are built automatically with an ASR model and a speaker verification model as judges, and a frozen reference model keeps the policy from drifting. It fixes hallucinations cheaply, but only what the judges can measure.

## Key Concepts
- **TTS hallucination** — audio that does not match the text: skipped words, repeated words, mispronunciation, strange sounds (silence, mumbling, noise), voice drift.
- **Next token prediction / teacher forcing** — normal training; the model always sees real previous tokens, never its own mistakes (exposure gap).
- **Preference optimization** — train on two outputs for the same input plus a label of which is preferred.
- **Reward model approach** — separate model scores outputs, then RL updates the TTS model; works but needs an extra model and a complex loop.
- **DPO** — trains directly on (chosen, rejected) pairs, no reward model. Each example = text + chosen clip + rejected clip.
- **Policy model** — the model being trained. **Reference model** — frozen copy from before DPO.
- **Margin / loss / beta** — see formula below; beta (often about 0.1) controls how far the policy may move from the reference.
- **WER** — word error rate from the ASR judge (lower is better). **Speaker similarity** — from the speaker verification model (higher is better).

## How It Works

### Why normal training fails
- Mistakes are intermittent: of 8 generations, 6 perfect, 1 skips a word, 1 repeats. The model knows the answer but is unreliable.
- At inference the model uses its own tokens; one slightly wrong token conditions the next, so errors compound (repeats, skipped half-sentence).
- Training teaches "what good speech looks like", never "what a mistake looks like".
- Analogy: a teacher says "the first was better, do more of that."

### Building pairs (no human listening)
1. Generate the same sentence several times (e.g. 8) with sampling randomness.
2. ASR model transcribes each clip; compare to text to get WER.
3. Speaker verification model gives speaker similarity to the requested voice.
4. Combine scores and rank; best = chosen, worst = rejected. Keep the pair only if the gap is clear (near-equal pairs teach little).
5. Repeat for thousands of sentences, deliberately choosing tricky ones (long, numbers, repeated words).

- Example: Koel-TTS (NVIDIA) ranks its own outputs with ASR + speaker verification.
- Human raters capture naturalness and emotion better but are slow and costly, so automatic judges are practical at scale.

### One DPO training step
1. Both models give the probability of the chosen clip (product of its speech-token probabilities).
2. Both models give the probability of the rejected clip.
3. Combine into the margin: large positive means the policy moved toward chosen and away from rejected.
4. Turn the margin into a loss (small margin gives big loss) and update the policy.

$$
\text{margin}=\log\frac{P_{policy}(chosen)}{P_{ref}(chosen)}-\log\frac{P_{policy}(rejected)}{P_{ref}(rejected)}
$$

$$
\text{loss}=-\log\big(\sigma(\beta\cdot \text{margin})\big)
$$

- log turns a ratio into one number (ratio above 1 gives positive); sigmoid maps to 0 to 1.

### Why a reference model
- Without it, the easiest way to lower the rejected clip is to change a lot and produce odd, robotic or flat audio.
- Ratios against the reference reward relative movement; beta keeps the model near its start. Small beta = move further, large beta = stay close.
- Result: mistakes fixed while rhythm and voice are kept.

### Worked example
Text "Please call me back after lunch."; chosen = correct, rejected = "after" twice; beta = 0.1.

| Stage | Clip | P_ref | P_policy |
|---|---|---|---|
| Start | Chosen | 0.20 | 0.20 |
| Start | Rejected | 0.25 | 0.25 |
| Later | Chosen | 0.20 | 0.30 |
| Later | Rejected | 0.25 | 0.10 |

- Start: model slightly prefers the rejected clip (explains repeats). Margin = 0, sigmoid(0) = 0.5, loss = 0.693.
- Later: log(1.5) = 0.405; log(0.4) = -0.916; margin = 1.321; sigmoid(0.132) = 0.533; loss = 0.629.
- Drop looks small because beta is 0.1, but accumulates over many steps and thousands of pairs.
- (Probabilities are toy values; real clip probabilities are much smaller.)

## Diagram

### Building a preference pair
```mermaid
flowchart TD
    A["Text sentence"] --> B["TTS model generates 8 clips"]
    B --> C["ASR model scores errors (WER)"]
    B --> D["Speaker verification scores voice"]
    C --> E["Rank clips by combined score"]
    D --> E
    E --> F["Best clip = chosen"]
    E --> G["Worst clip = rejected"]
    F --> H["DPO training pair"]
    G --> H
```

## Trade-offs & Pitfalls
Works well:
- Hallucinations (ASR catches skips/repeats/junk, labels mostly right).
- Speaker similarity (speaker verification scores voice).
- Hard sentences (training focused where model is weak).
- Low cost: no human listeners, no reward model.

Struggles:
- Weak judges give wrong labels; mitigate with two ASR models and keep only pairs where both agree.
- Over-optimizing for judges (e.g. very slow, over-clear speech with low WER but unnatural); keep beta large enough and check with real listeners.
- Hard-to-measure qualities (emotion, expressiveness, rhythm).
- No good clip at all: if all 8 tries are wrong there is no chosen clip; DPO cannot teach what the model never says correctly.
- Fixed pairs go stale as the model improves; newer methods generate fresh pairs during training.

## FAQ
- Humans needed? No; ASR and speaker verification act as judges.
- Beta value? Often about 0.1.
- Teach a sentence it never gets right? No.
- Why skip near-equal pairs? They give a weak, unclear signal.

## Key Takeaways
- TTS errors come from the train/inference gap: the model never sees its own mistakes in normal training.
- DPO trains on chosen vs rejected clips directly, with no reward model.
- Pairs are built by sampling many clips and ranking with ASR WER plus speaker similarity.
- Loss = -log(sigmoid(beta * margin)); margin is measured against a frozen reference model.
- The reference model and beta stop drift into robotic audio.
- DPO only improves what judges can measure and only picks the better of what the model already produces.
- Guard against judge errors (two ASR models) and judge over-fitting (human checks).
