# What is Positional Encoding in Transformers? Sinusoidal, Learned, RoPE, and ALiBi Explained

> **Step 3: Generative AI and the Transformer Architecture** · ⏱️ 15 min read · [Read original](https://outcomeschool.com/blog/positional-encoding-in-transformers)

## TL;DR
Attention treats tokens like a bag, so a Transformer cannot tell "dog bites man" from "man bites dog". Positional Encoding injects order, either by adding a position vector to the embedding (Sinusoidal, Learned) or by changing the attention score (RoPE, ALiBi). Modern LLMs mostly use RoPE.

## Key Concepts
- **Attention score** — query of token A times key of token B, summed; higher means more attention. In an LLM a token sees only itself and earlier tokens.
- **Positional Encoding** — gives each token a "seat number" along with its meaning.
- **Absolute position** — exact index ("position 57").
- **Relative position** — distance between two tokens ("3 tokens before"). Matters more for language.
- **Slope (m)** — fixed, non-learned ALiBi penalty rate.
- **Attention head** — one of many parallel attention blocks, each looking for different patterns.

## How It Works

### Why position is needed
- Embeddings of "dog", "bites", "man" are identical in both sentences; attention has no clue which came first, so both look almost the same although the meanings differ.

### Two families
- **Add position to the embedding** before the first layer: Sinusoidal, Learned.
- **Put position inside Attention** (embedding untouched): RoPE, ALiBi.

### Sinusoidal (original 2017 "Attention Is All You Need")
$$
PE(pos,2i)=\sin\!\left(\frac{pos}{10000^{2i/d}}\right),\quad PE(pos,2i+1)=\cos\!\left(\frac{pos}{10000^{2i/d}}\right)
$$

- `pos` = token position, `d` = embedding size; even slots use sine, odd use cosine. The denominator grows per slot pair, so the first pair moves fast and the last pair slowly.
- Example d = 4: `PE(pos) = [sin(pos), cos(pos), sin(pos/100), cos(pos/100)]`
  - pos 0: [0.00, 1.00, 0.00, 1.00]
  - pos 1: [0.84, 0.54, 0.01, 1.00]
  - pos 2: [0.91, -0.42, 0.02, 1.00]
  - pos 3: [0.14, -0.99, 0.03, 1.00]
- Clock analogy: fast and slow hands together give the exact time. Final input = embedding of "dog" + PE(2).
- Pros: nothing to learn; works in theory for any position; PE(pos+k) follows a fixed rule from PE(pos), helping relative positions.
- Cons: weak on positions much beyond training; position is mixed into the meaning vector, so the model must separate them.

### Learned
- Table with one row per position (e.g. 512 rows), each the embedding size, random at start and trained like other parameters; row is added to the token embedding. Used in BERT, GPT-2.
- Pros: simple; fits its own data.
- Cons: hard limit (no row for position 512+); late positions are seen less in training (most texts are short) so they are learned worse.

### Absolute vs relative
- "the cat sat" at the start vs at position 1,000: absolute positions of "cat" are 1 vs 1,001 (look very different); relative, "cat" is 1 before "sat" in both (identical). Sinusoidal and Learned are absolute; RoPE and ALiBi are built on relative.

### RoPE (Rotary Position Embedding)
- Rotate query and key (as small 2-number arrows) by an angle growing with position, e.g. 10 degrees per position. Rotation keeps length, so the score changes only through the angle between them.
- Example: query at 5 (50 deg), key at 2 (20 deg): gap 30. At 105 and 102: 1,050 - 1,020 = 30. Same score; it depends only on distance 3.
- Rotated by absolute position, yet the score depends only on relative position.
- Real models split vectors into many pairs, each rotating at a different speed (like the sinusoidal fast/slow slots). Used by Llama, Qwen.
- Pros: captures relative position; leaves the embedding alone (only query and key change); works very well.
- Cons: poor on text much longer than training (unseen angles). Reduced by Position Interpolation and YaRN.

### ALiBi (Attention with Linear Biases)
- No position numbers at all. Final score = attention score - m x distance.
- Example, m = 0.5:

| Token | Distance | Score | Penalty | Final |
|---|---|---|---|---|
| sat | 0 | 4.0 | 0.0 | 4.0 |
| cat | 1 | 3.0 | 0.5 | 2.5 |
| The | 2 | 2.0 | 1.0 | 1.0 |

- Each head gets a different slope (1/2, 1/4, 1/8, ...): big slope focuses nearby, small slope can look far. Used by BLOOM, MPT.
- Pros: simple; nothing to learn or add; handles longer-than-training text well since the rule works for any distance.
- Cons: always biases toward nearby tokens, so far information is harder to use; RoPE is more popular for large models.

### Comparison

| Method | Where position goes | Learned? | Abs/Rel | Longer than training | Used in |
|---|---|---|---|---|---|
| Sinusoidal | Added to embedding | No | Absolute | Weak | Original Transformer |
| Learned | Added to embedding | Yes | Absolute | Not possible | BERT, GPT-2 |
| RoPE | Rotates query and key | No | Relative | Weak, better with YaRN | Llama, Qwen |
| ALiBi | Penalty on score | No | Relative | Good | BLOOM, MPT |

## Diagram(s)

### Where each method injects position
```mermaid
flowchart TD
    A["Token embedding"] --> B{"How is position given?"}
    B -->|"added to embedding"| C["Sinusoidal<br/>formula-based"]
    B -->|"added to embedding"| D["Learned<br/>trained table"]
    B -->|"inside attention"| E["RoPE<br/>rotate query and key"]
    B -->|"inside attention"| F["ALiBi<br/>penalty on score"]
    C --> G["Attention"]
    D --> G
    E --> G
    F --> G
```

## Trade-offs & Pitfalls
- Choice: RoPE is the most common for new LLMs; ALiBi when longer text must work without extra effort; Sinusoidal and Learned mostly in older models.
- Learned tables cannot read beyond their row count.
- RoPE alone fails on long text; ALiBi's distance penalty can hurt distant retrieval.

## Key Takeaways
- Attention is order-blind; positional encoding restores token order.
- Sinusoidal and Learned add absolute position to the embedding; RoPE and ALiBi act inside attention with relative position.
- RoPE rotates query and key so the score depends only on distance; it does not change the embedding.
- ALiBi subtracts slope x distance from scores; slopes are fixed and differ per head.
- Learned encoding has a hard length cap; ALiBi extrapolates best; RoPE needs PI or YaRN to extend.
- Llama and Qwen use RoPE; BLOOM and MPT use ALiBi; BERT and GPT-2 use Learned.
