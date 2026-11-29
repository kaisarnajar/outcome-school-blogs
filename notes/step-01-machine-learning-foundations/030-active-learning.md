# How does Active Learning pick which data to label?

> **Step 1: Machine Learning Foundations** · ⏱️ 15 min read · [Read original](https://outcomeschool.com/blog/active-learning)

## TL;DR
Active Learning lets the model choose which unlabeled examples a human should label next, namely the ones it is most unsure about. It runs as a train, pick, label, retrain loop until the model is good enough or the budget is spent. It gives a stronger model for the same labeling budget, which matters when labels are expensive.

## Key Concepts
- **Label** — the correct answer attached to an example.
- **Passive learning** — we hand the model a big labeled pile, and it has no say in what it learns from.
- **Active Learning** — the model asks for labels on the examples that will help it learn the most.
- **Probability** — how likely the model thinks each answer is; all add up to 1 (100 percent). Softmax produces them from raw scores.
- **Margin** — probability of the top answer minus the second answer.
- **Entropy** — how spread out the probabilities are: low when one answer dominates, high when spread evenly.
- **Committee** — several models trained slightly differently on the same labeled data.

## How It Works

### The problem
- Labeling is slow and expensive: 1 million photos for a cat-vs-dog model would take a team many months.
- Clear photos (obvious cat in good light) teach almost nothing. A blurry, ambiguous photo teaches a lot.
- Random picking mostly returns easy photos, wasting human effort. Better: label what the model is most confused about.

### The picking loop
1. Start with a small labeled set (a few hundred, labeled by hand).
2. Train a model on it (weak is fine).
3. Run the model on all unlabeled examples: guess plus confidence.
4. Pick the examples it is most unsure about (the heart of Active Learning).
5. Send only those to a human to label.
6. Add them to the labeled set.
7. Go back to step 2. Repeat until the model is good enough or the budget runs out.

### Strategies
| Strategy | What it looks at | Picks |
|---|---|---|
| Uncertainty Sampling | Single highest probability | Examples where even the top answer has low confidence |
| Margin Sampling | Gap between top two answers | Smallest gap (model torn between two) |
| Entropy Sampling | All probabilities together | Highest entropy (bets spread across many answers) |
| Query by Committee | Votes of several models | Most disagreement among members |
| Diversity Sampling | How different examples are from each other | A varied mix covering many situations |

- **Uncertainty Sampling** — simplest and most popular. "70 cat, 30 dog" is fairly sure. "52 cat, 48 dog" is nearly a coin flip, so label it.
- **Margin Sampling** — Example A: 60 cat, 38 dog, 2 rabbit, margin 22. Example B: 45 cat, 44 dog, 11 rabbit, margin 1, so B is picked. Useful with more than two answers because it focuses on the two competing ones.
- **Entropy Sampling** — Example A: 90/7/3 gives low entropy. Example B: 34/33/33 gives high entropy, so B is picked. One number for total confusion across all answers, good with many classes (e.g. ten animal types). Only the idea is needed, not the math.
- **Query by Committee** — one model can be wrong about its own confusion. Five models: 3 say cat, 2 say dog is heavy disagreement, so label it. All 5 say cat means skip.
- **Diversity Sampling** — confusing examples can all look alike (100 similar blurry photos teach the same lesson 100 times). Spread picks across different situations (blurry indoor, outdoor, strange lighting). In practice combine with the confusion strategies: confusing and different gives the most learning for the least labeling.

### Walkthrough (10,000 photos, budget 1,000, Margin Sampling)
- Round 1: label 200 by hand and train a first model.
- Round 2: model scores the remaining 9,800. "51 cat, 49 dog" has margin 2 (tiny). "97 cat, 3 dog" has margin 94 (large). Sort by margin ascending, take the top 200 most confusing, human labels them, total 400, retrain.
- Rounds 3 to 5: repeat with 200 each time, reaching 1,000 and ending the budget.

| Round | Action | Total labeled |
|---|---|---|
| 1 | label 200 by hand | 200 |
| 2 | pick 200 confusing | 400 |
| 3 | pick 200 confusing | 600 |
| 4 | pick 200 confusing | 800 |
| 5 | pick 200 confusing | 1000 |

A model trained on these 1,000 chosen photos is often better than one trained on 1,000 random photos, with the same budget.

## Diagram(s)

### The Active Learning loop
```mermaid
flowchart TD
    A["Small labeled set"] --> B["Train the model"]
    B --> C["Model scores unlabeled data<br/>guess + confidence"]
    C --> D["Pick most confusing examples<br/>uncertainty, margin, entropy, committee, diversity"]
    D --> E["Human labels only those"]
    E --> F["Add to labeled set"]
    F --> G{"Good enough or budget done?"}
    G -->|"no"| B
    G -->|"yes"| H["Stop"]
```

## Trade-offs & Pitfalls
- **Use when:** labeling needs an expert (e.g. doctor labeling medical scans), millions of unlabeled examples but a small labeling budget, or new confusing data keeps arriving.
- **Skip when:** labeling is cheap and fast (just label a lot), or the dataset is already small and fully labeled (nothing to pick).
- Confusion-only strategies can pick near-duplicate examples, so combine with Diversity Sampling.
- A single model's confusion can be unreliable, so a committee helps.
- Related: Semi-Supervised Learning also makes the most of little labeled and much unlabeled data.

## FAQ
- Why not random examples? → Most are easy ones the model already gets right, wasting effort. Chosen examples give a better model for the same budget.
- Uncertainty vs Margin Sampling? → Uncertainty uses only the top probability. Margin uses the gap between the top two, which helps with more than two answers.
- Why combine Diversity with confusion strategies? → Confusing examples can all be alike, so diversity avoids repeating one lesson.
- When to stop? → When the model is good enough or the budget is spent (1,000 labels at 200 per round is 5 rounds).

## Key Takeaways
- Active Learning lets the model choose which examples a human labels, instead of labeling everything.
- It is a loop: train, score unlabeled data, pick the most useful, label, add, retrain.
- Random picking wastes effort on easy examples the model already knows.
- Uncertainty uses the top probability, margin uses the top-two gap, entropy uses the whole distribution.
- Query by Committee picks examples where several models disagree most.
- Diversity Sampling avoids redundant picks, and is usually combined with a confusion strategy.
- Best when labels are expensive and unlabeled data is plentiful.
- Same budget, often a stronger model than random labeling.
