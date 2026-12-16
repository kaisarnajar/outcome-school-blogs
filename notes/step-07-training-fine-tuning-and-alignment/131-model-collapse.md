# How does Model Collapse work?

> **Step 7: Training, Fine-Tuning, and Alignment** · ⏱️ 12 min read · [Read original](https://outcomeschool.com/blog/model-collapse)

## TL;DR
Model collapse happens when models are trained repeatedly on data produced by earlier AI models. Rare cases vanish first and small errors accumulate, so each generation loses variety until output is narrow, repetitive, and wrong. It is hard to notice early, so prevention means keeping real human data in the mix.

## Key Concepts
- **AI-generated data** — text, images, or content created by an AI, not a human. The internet now has lots of it, so web-scraped training data silently includes it.
- **Model collapse** — training again and again on AI-made data; the model forgets the real world, copies earlier models' mistakes, and quality drops each generation.
- **Generation** — each new model trained on the previous model's output.
- **Tails** — the rare, unusual cases; they disappear first.
- **Spread** — how widely values scatter around the average (big spread = variety).

## How It Works
### The loop
Only Model 1 sees real human data; every later model learns from the previous model's output, so the real world is never seen again. Analogy: copying a copy of a drawing of a dog, ten times; rare details (ear spots, tail shape) vanish and only common average shapes remain.

### Why it happens
1. **Rare events are lost first** — models learn common things well and rare things little, and when generating they mostly output common ones. Example: 95 of 100 people own a common phone, 5 a rare one; the output has few rare phones, the next model thinks they barely exist, and after a few generations they disappear.
2. **Small errors accumulate** — each model makes small mistakes; the next model treats them as truth and adds its own, so it drifts from reality. (Related: Recursive Self-Improvement slowed by the same pile-up of errors.)

### Numeric walkthrough
True average age is 40 with wide spread.
1. Model 1 trained on real data learns average 40 and full spread.
2. Its generated data favors middle ages; average near 40, spread narrower.
3. Model 2 trains only on that; spread shrinks again.
4. Model 3: young and old almost gone.

Eventually nearly everyone is the same age: variety gone, model believes the world has one average age.

### Code example
Start with 1000 ages from a Gaussian (mean 40, spread 15). Each generation: measure average and spread, multiply spread by 0.8 (rare values lost), resample. Output something like:
- Gen 1: avg 40.0, spread 12.0
- Gen 2: 40.1, 9.6
- Gen 3: 39.9, 7.7
- Gen 4: 40.0, 6.1
- Gen 5: 40.1, 4.9

Average stays about the same while spread keeps shrinking toward zero. Very simplified; real models are more complex but the reason is the same.

### Two stages
| Stage | Name | What happens |
|---|---|---|
| 1 | Early model collapse | Rare cases (tails) lost; still looks fine on common things; quiet, hard to notice |
| 2 | Late model collapse | Almost all variety lost; output narrow, repetitive, wrong |

### Prevention
- **Keep real human data** — always keep fresh human data in the training mix; never train only on AI data.
- **Mix old and new data** — do not replace; the original data keeps rare cases alive.
- **Label AI-generated content** — filter or control its share.
- **Check variety** — measure spread/variety before training; shrinking is an early warning.

## Diagram(s)
### The generational loop
```mermaid
flowchart TD
    A["Real human data"] --> B["Model 1<br/>quality good"]
    B --> C["AI-generated data from Model 1"]
    C --> D["Model 2<br/>a bit worse"]
    D --> E["AI-generated data from Model 2"]
    E --> F["Model 3<br/>even worse"]
```

### Prevention
```mermaid
flowchart LR
    H["Fresh human data"] --> M["Training mix"]
    O["Original data kept"] --> M
    AI["AI-generated data<br/>labeled and limited"] --> M
    M --> V["Check variety before training"]
```

## Trade-offs & Pitfalls
- Early collapse looks fine on everyday questions, so damage is done before it is noticed.
- Scraping the internet unknowingly brings in AI-generated data.
- AI data is not forbidden, but it cannot be the only source.

## Key Takeaways
- Model collapse = repeated training on AI-generated data degrades quality over generations.
- Rare cases (tails) vanish first because models over-produce common outputs.
- Small errors compound across generations.
- Spread shrinks while the average stays similar, so variety is lost silently.
- Two stages: early (tails lost, hidden) and late (narrow, repetitive output).
- Prevent by keeping human data, mixing old and new, labeling AI content, and monitoring variety.

## FAQ
- **Why does it matter more today?** The internet has lots of AI content, so new training sets include it unknowingly.
- **Does it happen suddenly?** No, slowly over generations; early stage looks fine.
- **What is lost first?** The rare cases (tails).
- **Can we train on AI data at all?** Yes, but not alone; keep and mix in real human data.
