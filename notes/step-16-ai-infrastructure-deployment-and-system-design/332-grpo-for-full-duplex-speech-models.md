# How does GRPO reinforcement learning improve a full-duplex speech model?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 17 min read · [Read original](https://outcomeschool.com/blog/grpo-for-full-duplex-speech-models)

## TL;DR
GRPO lets a full-duplex model attempt several rollouts on the same conversation, score each with simple timing rules, and push toward those that beat the group average. This teaches when to speak or stay quiet, which supervised training does not. Plain GRPO damages the words, so ASPIRin projects the action space to just "speak" vs "silent" so only timing is updated.

## Key Concepts
- **Full-duplex speech model** — listens and speaks simultaneously. Moshi (Kyutai) runs about 12.5 steps/s, producing a text token and audio tokens each step; a padding token means "no word now".
- **Policy / rollout / reward** — the model / one full try / a number scoring that try.
- **GRPO (Group Relative Policy Optimization)** — RL method from DeepSeek (math reasoning) that rewards each try by how far it is above or below the group average.
- **PPO** — earlier method needing a value model (critic), costly in memory and time; GRPO drops it and uses the group average as baseline.
- **ASPIRin** — April 2026 method (National Taiwan University, ASUS, NVIDIA) applying GRPO to Moshi.
- **Generative collapse** — plain GRPO on text tokens makes words worse, training unstable, repeated phrases.
- **Action Space Projection** — collapse the vocabulary into two choices: Speak (any word) and Silent (padding).
- **KL penalty / reference model** — keeps the model near a frozen copy of the original.

## How It Works
### Why normal training is not enough
Supervised training copies recorded humans step by step. For timing it fails because:
- Only one right answer is shown (0.4 s and 0.6 s replies are both fine).
- Few steps matter for timing and they get lost among easy steps.
- The model never sees consequences of its own choices (e.g. interrupting).
Result: talks over pauses or waits too long. RL gives direct good/bad feedback. For timing the score is easy: did it interrupt, did it reply quickly?

### GRPO step by step
1. Take user-side audio (speaks, pauses, speaks, stops).
2. Model produces its side several times with sampling randomness, so rollouts differ.
3. Reward each rollout.
4. Compare with the group:

$$
\text{Advantage} = \frac{\text{Reward} - \text{Average}}{\text{Spread}}
$$

Example, rewards A 0.9, B 0.5, C 0.7, D 0.3: average 0.6, standard deviation about 0.22.

| Rollout | Reward | Advantage |
|---|---|---|
| A | 0.9 | +1.34 |
| B | 0.5 | -0.45 |
| C | 0.7 | +0.45 |
| D | 0.3 | -1.34 |

5. Update: choices in positive-advantage rollouts become more likely, negative ones less likely.

### Timing as a reward (ASPIRin)
Two rule-based scores per rollout, over utterances (continuous stretches of speech):
- **Interruption score** — fraction of model utterances overlapping user speech by 1 s or less.
- **Response score** — fraction of model utterances starting within 1 s after the user's latest utterance ended.

$$
\text{Total Reward} = \text{Interruption Score} \times \text{Response Score}
$$

Example: 4 utterances, 3 pass overlap (0.75), 2 pass gap (0.5), reward 0.375. Multiplying matters: a slow model gets perfect interruption score, an instant one perfect response score; the product is high only when both are.

### The problem with plain GRPO
- The reward is about "when", but the update raises the probability of exact tokens picked from the whole vocabulary. Every word in a high-reward rollout (including repeated or meaningless ones) becomes likelier, so words drift: generative collapse.

### Separating when from what
- Combine all real word tokens into one "speak" score and padding into one "silent" score, convert to two probabilities summing to 1 (e.g. speak 0.7, silent 0.3). GRPO updates only this two-way decision; word choice still comes from normal training.
- Repeated 2-word phrases fell from 0.117 to 0.054; repeated 3-word phrases from 0.072 to 0.029 (more than half).
- DuplexPO follows the same idea, applying a GRPO-style update only to short windows around key moments such as a user interruption.

### Staying close to the original
KL penalty (Kullback-Leibler divergence) compares speak/silent probabilities with a frozen reference model; also applied on the two-choice projection, weight 0.001 (gentle).

### Results (Full-Duplex-Bench)
Benchmark covers user pausing, backchannel, turn end, interruption; measure is Takeover Rate.
- Pauses and backchannels: takeover down 1-7 percent versus original Moshi (interrupts less).
- Turn ends and interruptions: takeover up 2-4 percent (responds more reliably).
- Response time after an interruption: about 1.16 s to 0.99 s.
- Cost: GPT-4o quality rating 3.89 to 3.73 (1-5 scale); plain GRPO dropped to 3.25.

## Diagram(s)
### GRPO training loop
```mermaid
flowchart TD
A["Same user audio"] --> B["Model makes several rollouts<br/>A, B, C, D"]
B --> C["Timing rules give rewards"]
C --> D["Advantage vs group average"]
D --> E["Push toward above-average rollouts<br/>speak or silent decision only"]
E --> F["KL penalty to reference model"]
F --> B
```

### Action space projection
```mermaid
flowchart TD
A["Full vocabulary<br/>word tokens + padding"] --> B["Combine into 2 choices"]
B --> C["Speak<br/>any word"]
B --> D["Silent<br/>padding"]
C --> E["GRPO updates only this 2-way decision"]
D --> E
```

## Trade-offs & Pitfalls
- **Works well:** clear timing rules give cheap, reliable rewards; no judge model (timestamps) and no value model (group baseline); words largely protected by projection.
- **Fails:** rules ignore meaning (well-timed wrong reply still scores high); fixed 1-s thresholds (thoughtful questions deserve longer pauses than "What time is it?"); ASPIRin used only 2 rollouts per input, so one is always good and one bad unless tied (rough signal); some quality loss remains.

## Key Takeaways
- Supervised training gives one right answer and no feedback on own behavior; RL fixes timing.
- GRPO judges each rollout against its group (reward minus mean over spread), no value model needed.
- Reward = interruption score times response score, from timestamps only.
- Plain GRPO on text tokens causes generative collapse because reward is about "when" but the update changes "what".
- Action Space Projection reduces the choice to speak vs silent so only timing is trained.
- A KL penalty to a frozen reference model prevents drift.
- Gains in takeover behavior and speed come with a small answer-quality cost.
