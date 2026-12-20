# How does Model Merging work?

> **Step 7: Training, Fine-Tuning, and Alignment** · ⏱️ 18 min read · [Read original](https://outcomeschool.com/blog/model-merging)

## TL;DR
Model merging combines the weights of two or more models of the same architecture into one new model with no new training and no data. Plain averaging often blurs skills; SLERP blends two models along a curve, TIES resolves sign conflicts among many fine-tuned models by voting, and DARE randomly drops most deltas and rescales the rest to cut interference.

## Key Concepts
- **Weights** — the learned numbers (e.g. 0.42, -1.3) that decide model behavior; like exact ingredient quantities in a recipe.
- **Model merging** — combining weights of existing models into one that has the strengths of all.
- **Base model** — original model before extra training. **Fine-tuning** — training it a bit more on a new task.
- **Delta** — fine-tuned weights minus base weights (the change fine-tuning added).
- **Linear interpolation** — simple averaging; a straight line between two weight sets.
- **t** — SLERP blend amount.

## How It Works
### What merging is
Example: one model good at code, another good at Hindi; merge to get both without training. Works because models share the same structure, so weights at the same position line up and can be combined one by one. Requires the same architecture and shape.

### Why merge
- Cheap (no expensive training), fast (minutes, not weeks), no training data needed, combines skills.

### Simple averaging
Merged weight = $(a+b)/2$, e.g. (0.4 + 0.8)/2 = 0.6. Code on [0.4,0.2,0.9] and [0.8,0.6,0.1] gives [0.6, 0.4, 0.5]. Also called Linear Interpolation. Often weak: merging two strong models can be worse than both, since weights pointing in different directions get shrunk and blurred.

### SLERP (Spherical Linear Interpolation)
- Blend along a curve on a sphere, not a straight line. Analogy: travel along Earth's curved surface instead of a straight tunnel through it. Keeps weight magnitude steady and preserves structure.
- Blend value t: 0 = fully first model, 1 = fully second, 0.5 = balanced mix.

$$
\text{SLERP}(A,B;t)=\frac{\sin((1-t)\theta)}{\sin\theta}A+\frac{\sin(t\theta)}{\sin\theta}B
$$

- $\theta$ is the angle between the two weight vectors (from cosine similarity via `arccos`).
- Normally only two models at a time; for more, merge two then merge the result with the next.

### TIES (Trim, Elect Sign, and Merge)
Problem: with many models, they conflict (two push a weight up, one pulls down); averaging gives a weak, confused result. TIES works on deltas:
1. **Trim** — drop small deltas, keep the largest changes.
2. **Elect Sign** — sum deltas per weight; positive total means direction up, negative means down (bigger changes get bigger votes).
3. **Merge** — keep only deltas agreeing with the elected sign, average them, add to the base model weight.

Example: deltas +0.8, +0.5, -0.6 all kept. Sum = +0.7, so sign is up. Keep +0.8, +0.5, ignore -0.6. Average = 0.65, added to base weight.

### DARE (Drop And REscale)
Problem: deltas from many fine-tuned models overlap and interfere.
1. **Drop** — randomly zero most deltas; per the paper, often about 90% can be dropped and the model still works.
2. **Rescale** — divide survivors by fraction kept to preserve overall strength (keep 10% means 10x bigger).

$$
\Delta' = \frac{m \odot \Delta}{1-p}
$$

Here $m$ is the random keep mask and $p$ the drop rate. Same drop-and-rescale idea as Dropout. DARE is often used before TIES: thin each model with DARE, then merge with TIES.

### Comparison
| Point | SLERP | TIES | DARE |
|---|---|---|---|
| Full form | Spherical Linear Interpolation | Trim, Elect Sign, Merge | Drop And REscale |
| Main idea | Blend along smooth curve | Vote on direction, remove conflicts | Drop most changes, rescale rest |
| Models | Usually two | Many | Many |
| Solves | Weak straight-line blend | Models fighting over direction | Changes piling up and interfering |
| Works on | Raw weights | Deltas from base | Deltas from base |
| Combined | Alone for two models | Often after DARE | Often before TIES |

### When to use which
- SLERP: smoothly blend just two models; simplest strong choice.
- TIES: many models that disagree.
- DARE: many changes piling up and interfering.
- DARE then TIES: clean first, then merge.

## Diagram(s)
### TIES steps on one weight position
```mermaid
flowchart TD
    D["Deltas: +0.8, +0.5, -0.6"] --> T["Trim<br/>drop small deltas (all kept here)"]
    T --> E["Elect Sign<br/>sum = +0.7, so up"]
    E --> M["Merge<br/>keep +0.8 and +0.5, ignore -0.6"]
    M --> A["Average = 0.65"]
    A --> B["Add 0.65 to base weight"]
```

### Choosing a merge method
```mermaid
flowchart TD
    Q{"How many models?"}
    Q -->|"two"| S["SLERP"]
    Q -->|"many, conflicting directions"| TI["TIES"]
    Q -->|"many, deltas interfering"| DA["DARE"]
    DA -->|"then"| TI
```

## Trade-offs & Pitfalls
- Same architecture is mandatory; differently built models cannot be merged.
- Simple averaging can make the result worse than both parents.
- SLERP is pairwise only; multi-model merges need chaining.
- Conflicts between models weaken plain averages (fixed by TIES voting).
- Random dropping in DARE relies on rescaling to keep strength.

## FAQ
- Different architectures? → No; weights must line up.
- Needs training data or GPU training? → No; merge existing weights directly, in minutes.
- SLERP with more than two models? → Not in one step; chain pairwise merges.
- How much can DARE drop? → Often about 90%, then rescale by the kept fraction.

## Key Takeaways
- Merging blends existing models' weights: no training, no data, cheap and fast.
- Requires identical architecture so weights align position by position.
- Plain averaging (linear interpolation) can blur skills and underperform.
- SLERP walks a curved path with blend t, usually for two models.
- TIES: Trim, Elect Sign, Merge on deltas to remove sign conflicts.
- DARE: randomly drop (about 90%) deltas and rescale by 1/(1-p).
- DARE then TIES is a common combination for many models.
