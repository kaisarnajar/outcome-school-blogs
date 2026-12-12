# How does Matryoshka Representation Learning work?

> **Step 9: Vector Search and Retrieval-Augmented Generation (RAG)** · ⏱️ 13 min read · [Read original](https://outcomeschool.com/blog/matryoshka-representation-learning)

## TL;DR
Matryoshka Representation Learning (MRL) trains one model whose single long embedding packs the most important meaning into its first few numbers. We can then cut the vector to any prefix length (64, 128, 256, ...) and it still works, so one model serves many speed/accuracy budgets. Only the training loss changes, not the model's shape.

## Key Concepts
- **Embedding** — list of numbers (vector) capturing meaning; its count of numbers is its length. Similar things get similar numbers (cat and dog close, rocket far).
- **Representation** — another word for the embedding.
- **Matryoshka doll** — Russian nesting doll; each smaller doll is complete and sits inside a bigger one. Likewise each short prefix of the embedding is complete and usable, nested inside the full vector.
- **Loss** — error score telling the model how far off it is; lower is better.
- **Graded sizes** — list of prefix lengths chosen before training, e.g. 64, 128, 256, 512, 768.

## How It Works

### The problem with fixed-size embeddings
- A normal model gives one fixed length, e.g. 768. Long vectors are accurate but heavy: more memory to store, more time to compare.
- Example: searching 100 million products means storing one embedding per product and comparing the query against all of them, which is slow and expensive.
- Sometimes we want short (fast, cheap), sometimes long (accurate); a normal model cannot be shortened without losing meaning.

### The naive fix and why it fails
- Train a separate model per size (64, 128, 256, 512, 768): 5 sizes = 5 models = 5 times the cost, stored separately.
- Embeddings from different models do not match, so they cannot be mixed. A 6th size means training again.

### What MRL does
- Train one model so the first few numbers already carry the most important meaning; keep just the front and drop the rest.
- Full length 768: first 64 numbers are a complete usable embedding; first 128 slightly better; first 256 better; full 768 best. All inside the same vector.
- Choose how many front numbers to keep: small = fast and cheap, large = more accurate.

### How training works
- Normal training grades only the full embedding, so nothing forces the front part to be good alone.
- MRL grades many sizes at the same time: for each example, the model is scored at each chosen size, scores are added into one total, and the model learns to reduce that total.
- Because short sizes are graded too, the model must put the most useful meaning at the front.
- Model shape is unchanged; only the grading changes.

### Numeric walkthrough (length 8, graded sizes 2, 4, 8)
1. Model outputs `[0.91, 0.10, 0.40, 0.33, 0.05, 0.22, 0.18, 0.07]`.
2. Cut into prefixes: size 2 = `[0.91, 0.10]`; size 4 = `[0.91, 0.10, 0.40, 0.33]`; size 8 = full. No new numbers are created.
3. Error scores: size 2 = 0.30, size 4 = 0.18, size 8 = 0.09; total = 0.57. Smaller sizes have more error (less detail) as expected, but all are summed and the model reduces the total.
4. The size-2 error counts in the total, so the first 2 numbers are pushed to be as useful as possible (same for size 4).
5. At use time keep `[0.91, 0.10]`, drop the rest; no separate small model needed.

### Code idea
```python
def matryoshka_loss(embedding, target, sizes):
    total = 0.0
    for size in sizes:
        sub_embedding = embedding[:size]          # front numbers only
        total += loss_fn(sub_embedding, target)   # error at this size
    return total

def get_embedding(model, item, size):
    full = model.encode(item)   # full long vector, computed once
    return full[:size]          # keep front `size` numbers
```
- Always keep numbers from the front, never the middle or end.

## Diagram(s)

### Nested prefixes in one vector
```mermaid
flowchart LR
    A["Full embedding<br/>768 numbers"] --> B["First 64<br/>fast, cheap"]
    A --> C["First 256<br/>better accuracy"]
    A --> D["All 768<br/>best accuracy"]
    B -.->|"nested inside"| C
    C -.->|"nested inside"| D
```

### Training: grade many sizes, sum the errors
```mermaid
flowchart TD
    X["Training example"] --> M["Model"]
    M --> E["Full embedding"]
    E --> S1["Prefix size 64"]
    E --> S2["Prefix size 128"]
    E --> S3["Prefix size 768"]
    S1 --> L1["Loss 64"]
    S2 --> L2["Loss 128"]
    S3 --> L3["Loss 768"]
    L1 --> T["Total loss (sum)"]
    L2 --> T
    L3 --> T
    T --> U["Update model"]
```

## Trade-offs & Pitfalls
- A short embedding has somewhat more error than the full one (fewer numbers, less detail), yet is still complete and usable.
- Must keep the front numbers only; the middle or end do not hold the packed meaning.
- Sizes to grade must be chosen before training.

## Key Takeaways
- MRL trains one embedding whose prefixes of many lengths are each usable, like nested Matryoshka dolls.
- Training sums the loss over several prefix sizes, forcing the most important meaning to the front.
- Replaces training and storing one model per size (5 sizes = 5 times the cost), and avoids mismatched embeddings across models.
- Model shape is unchanged; only the loss changes.
- At runtime: encode once, slice `full[:size]`; small size = fast/cheap, large = accurate.
- Always truncate from the front, never the middle or end.
