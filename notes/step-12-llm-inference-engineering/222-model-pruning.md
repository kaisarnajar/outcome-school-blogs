# How does Model Pruning work?

> **Step 12: LLM Inference Engineering** · ⏱️ 14 min read · [Read original](https://outcomeschool.com/blog/model-pruning)

## TL;DR
Model Pruning removes the unimportant parts of a trained model (usually weights close to zero) so it becomes smaller and faster while accuracy stays almost the same. The usual flow is train, find the smallest weights, zero them, then fine-tune briefly to recover accuracy. It matters for phones, small devices, and cheaper server inference.

## Key Concepts
- **Pruning** — like a gardener cutting weak branches: remove weak parts, keep the model healthy but lighter.
- **Weight** — a number deciding how much importance to give a piece of information (how strongly two things are connected). Big weight = important (e.g. "pointy ears" for cat); near-zero weight = barely matters (e.g. "background color"). Big models have many near-zero weights.
- **Magnitude-based pruning** — the most common criterion: a very small weight does little, so remove it.
- **Neuron** — one tiny calculator in the model, with its own group of weights.
- **Fine-tuning** — training the pruned model again briefly so it adjusts to the missing weights.

## How It Works

### Why we need it
Modern models have billions of parts, which means: lots of space, slow answers, high battery/electricity use, hard to run on phones. Example: a great model built on a powerful computer is too big and slow for a mobile app. Pruning makes it small and fast enough.

### The flow
1. Train the model normally until accurate.
2. Look at all weights, find the smallest.
3. Set them to zero (the pruning step). A zero weight does no work, so it can be thrown away.
4. Fine-tune for a short time.

### Unstructured pruning
Remove individual weights wherever they are small, regardless of position.
- `[0.92, 0.01, 0.85, 0.03, 0.78, 0.02]` becomes `[0.92, 0, 0.85, 0, 0.78, 0]`.
- Advantage: can remove many weights, so the model can become very small.
- Disadvantage: zeros are scattered; normal hardware still stores and computes them like any number, so no guaranteed speed-up without special hardware or software.

### Structured pruning
Remove whole groups together, e.g. an entire neuron with all its weights.
- Example: Neuron A importance 0.90, B 0.04, C 0.88 -> remove B completely; 3 neurons become 2 (that part is one-third smaller).
- Advantage: model truly becomes smaller and faster on normal hardware.
- Disadvantage: removing a whole neuron can hurt accuracy more than removing tiny weights, so be careful.

### Numeric walkthrough (prune 50 percent)
Weights `[0.81, 0.02, 0.66, 0.05, 0.91, 0.01, 0.40, 0.03]`.
1. Sort: 0.01, 0.02, 0.03, 0.05, 0.40, 0.66, 0.81, 0.91.
2. Pick smallest half: 0.01, 0.02, 0.03, 0.05.
3. Zero them in the original list: `[0.81, 0, 0.66, 0, 0.91, 0, 0.40, 0]`.

### Magnitude pruning in code
Threshold = 0.10; loop over weights, replace with 0 if `abs(w) < threshold`, else keep. Gives the same result as above. Simple demo only; real pruning uses libraries on millions of weights, same core idea.

```python
pruned = [0 if abs(w) < 0.10 else w for w in weights]
```

### Fine-tuning after pruning
Removing weights costs a little accuracy; fine-tuning brings most of it back. Example: trained 95 percent -> pruned 90 percent -> fine-tuned 94 percent.

### One-shot vs Iterative pruning
| One-shot | Iterative |
|---|---|
| Removes many weights at once, fine-tunes once | Removes a few, fine-tunes, repeats |
| Faster | Slower (many repeats) |
| Accuracy can drop more | Accuracy better protected |
| Good for a quick result | Good for best final quality |

## Diagram(s)

### Pruning pipeline
```mermaid
flowchart LR
    A["Step 1<br/>Train model<br/>(accurate)"] --> B["Step 2<br/>Find smallest weights"]
    B --> C["Step 3<br/>Set them to zero<br/>(prune)"]
    C --> D["Step 4<br/>Fine-tune briefly"]
    D --> E["Smaller, faster model<br/>(almost as accurate)"]
```

### Unstructured vs structured
```mermaid
flowchart TD
    P["Pruning"] --> U["Unstructured<br/>single weights"]
    P --> S["Structured<br/>whole neurons / chunks"]
    U --> U1["Very small model<br/>scattered zeros<br/>no guaranteed speed-up"]
    S --> S1["Real speed-up on normal hardware<br/>riskier for accuracy"]
```

## Trade-offs & Pitfalls
- Advantages: smaller, faster, less memory/battery/electricity, runs on small devices.
- Disadvantages: accuracy loss if pruned too much; unstructured pruning may not speed up normal hardware; extra fine-tuning time.
- Cut too much and the model gets weak; cut just enough and it stays accurate.
- When to use: limited memory/power devices (phone, smartwatch, small sensor), or faster/cheaper server inference. Prune after full training, then fine-tune.
- Other ways to shrink a model: Quantization (fewer bits per weight) and Knowledge Distillation (small student copies big teacher).

## Key Takeaways
- Pruning removes low-importance weights (or neurons) to shrink and speed up a model.
- Magnitude-based pruning zeros the smallest-magnitude weights.
- Unstructured = scattered single weights (small but hardware may not speed up); structured = whole neurons (real speed-up, more accuracy risk).
- Always fine-tune after pruning (e.g. 95 -> 90 -> 94 percent).
- One-shot is fast but lossier; iterative is slower but better quality.
- Prune after training, not before; pruning, quantization, and distillation are complementary compression routes.
