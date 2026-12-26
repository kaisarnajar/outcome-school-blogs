# How does Gradient Checkpointing trade compute for memory?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 14 min read · [Read original](https://outcomeschool.com/blog/gradient-checkpointing)

## TL;DR
Gradient checkpointing saves GPU memory during training by storing only a few activations (checkpoints) in the forward pass and recomputing the dropped ones during the backward pass. The price is extra compute, roughly 20 to 35 percent slower training, in return for fitting bigger or deeper models or larger batches.

## Key Concepts
- **Forward pass** — input travels first layer to last to produce an answer.
- **Loss** — gap between the network's answer and the correct answer.
- **Backward pass** — goes last layer to first, computing gradients.
- **Gradient** — number saying in which direction and by how much to change a weight to reduce loss.
- **Activation** — output of a layer in the forward pass, handed to the next layer. The backward pass needs the exact numbers that flowed through a layer.
- **Checkpoint** — a saved point to return to; activations are kept here, dropped between checkpoints.

## How It Works

### The memory problem
Normal training saves every layer's activations in the forward pass, then reads them back in the backward pass. Fast, but memory-hungry: e.g. 100 layers at 1 unit each = 100 units. LLMs have hundreds of layers and large activations, so the GPU hits an out-of-memory error before finishing one round. Obvious fixes are poor: a bigger GPU is expensive and scarce; a smaller model or fewer examples per step can hurt quality.

### The idea
Save only a few checkpoints, throw away activations between them. When the backward pass needs a dropped activation, run a short forward pass from the nearest earlier checkpoint to rebuild it. Store a little, recompute the rest on demand.

### Walkthrough (9 layers, checkpoint every 3)
Checkpoints at L3, L6, L9.
1. L1-L3: save L3 only; drop L1, L2.
2. L4-L6: save L6 only; drop L4, L5.
3. L7-L9: save L9 only; drop L7, L8. Saved 3 activations instead of 9.
4. Backward needs L8 (dropped): start from checkpoint L6, recompute L7 and L8.
5. Use them for gradients, move on.
6. Next group: start from checkpoint L3, recompute L4, L5, use, continue.
Pattern: nearest checkpoint, recompute missing, use, continue backward.

### Compute vs memory trade
| Point | Normal training | Gradient checkpointing |
|---|---|---|
| Activations saved | All layers | Only checkpoints |
| Memory used | High | Low |
| Forward pass count | One | One, plus partial recomputation |
| Training speed | Faster | A little slower |
| Largest model that fits | Smaller | Larger |

- Rule of thumb: roughly one extra forward pass of work; backward costs about 2x forward, so about one third more work, i.e. around 20 to 35 percent slower.
- Same recompute-instead-of-store idea appears in Flash Attention (recomputes attention scores in backward).

### Code (PyTorch)
```python
from torch.utils.checkpoint import checkpoint

output = block(input_data)                                   # normal: saves all activations
output = checkpoint(block, input_data, use_reentrant=False)  # checkpointed
```
Only the block's input is saved; inside activations are dropped and recomputed automatically in backward. Recent PyTorch wants `use_reentrant` passed explicitly; `False` is recommended.

## Diagram(s)

### Which layers are saved (9 layers)
```mermaid
flowchart LR
    L1["L1<br/>drop"] --> L2["L2<br/>drop"] --> L3["L3<br/>SAVE"] --> L4["L4<br/>drop"] --> L5["L5<br/>drop"] --> L6["L6<br/>SAVE"] --> L7["L7<br/>drop"] --> L8["L8<br/>drop"] --> L9["L9<br/>SAVE"]
```

### Recomputation in the backward pass
```mermaid
sequenceDiagram
    participant B as Backward pass
    participant C as Checkpoint L6
    B->>C: Needs L7 and L8 activations (dropped)
    C->>B: Recompute L7, then L8 via short forward pass
    B->>B: Compute gradients using L7 and L8
    B->>B: Continue backward to next group
```

## Trade-offs & Pitfalls
- Use when training hits out-of-memory (very deep models, LLMs) or when you want a larger batch that does not fit.
- Do not use when the model already fits comfortably: it only slows training for no reason.
- Costs about 20 to 35 percent more training time.
- Not the only memory saver: Mixed Precision Training (16-bit numbers) is another.

## Key Takeaways
- The backward pass needs forward activations, so normal training stores them all, which blows up GPU memory.
- Gradient checkpointing keeps only checkpoint activations and recomputes the others from the nearest checkpoint.
- Trade: memory down a lot, training about 20 to 35 percent slower (about one extra forward pass).
- Enables bigger models and larger batches on the same GPU.
- In PyTorch, wrap a block with `checkpoint(..., use_reentrant=False)`.
- Skip it if memory is plentiful and speed matters most.
