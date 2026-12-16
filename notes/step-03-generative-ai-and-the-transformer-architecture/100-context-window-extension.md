# How do LLMs extend their Context Window? Position Interpolation and YaRN Explained

> **Step 3: Generative AI and the Transformer Architecture** · ⏱️ 15 min read · [Read original](https://outcomeschool.com/blog/context-window-extension)

## TL;DR
LLMs extend their Context Window by changing how positions are counted, so a model trained on short text reads much longer text with little extra training. RoPE breaks beyond the trained length because slow pairs reach unseen angles. Position Interpolation squeezes positions, NTK-aware scaling changes the base, and YaRN treats each pair by speed and sharpens attention.

## Key Concepts
- **Context Window** — max tokens the model can read and use at once (question, history, documents, answer). 1 token is roughly 3/4 of a word; 4,096 tokens is about 3,000 words or 10 pages.
- **RoPE pairs** — query and key split into pairs (small arrows) rotated by position-dependent angles; fast pairs separate close neighbors, slow pairs capture long distance. The angle difference tells distance.
- **Extrapolation** — going beyond the seen range.
- **Scale factor** — new length / old length.
- **Base** — RoPE number (often 10,000) that sets all pair speeds.

## How It Works

### Why not train on long text from the start
- Costly: attention cost grows roughly 4x when text doubles.
- Long training documents are rare.
- So: train short (e.g. 4,096), then extend with a little long-text training.

### RoPE example (near-real numbers)
Fast pair 60 deg per position, slow pair 0.01 deg per position (base 10,000: fastest about 57 deg, slowest under 0.01 deg).

| Position | Fast angle | Slow angle |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 60 | 0.01 |
| 2 | 120 | 0.02 |
| 100 | 6,000 | 1 |
| 4,095 | 245,700 | about 41 |

### Why long text fails
- Trained on 4,096, given 8,192: slow pair at position 8,191 is about 82 deg, never seen (max was about 41). Scores turn strange, quality drops sharply, output can be nonsense.
- The fast pair is fine; it completed many full circles and has seen every angle.
- Analogy: a student who knows one city's map meets a much larger map.

### Approach 1: Just use bigger positions (extrapolation)
- Feed positions 4,096+ and hope. Quality drops quickly after the training length.

### Approach 2: Position Interpolation (PI)
- Divide every position by the scale factor so all fall inside the known range. 4,096 to 8,192: factor 2. 8,191 becomes 4,095.5; 4,096 becomes 2,048; 3 becomes 1.5; 2 becomes 1.
- Slow pair at the end: 8,191 x 0.01 = about 82 (unseen) becomes 4,095.5 x 0.01 = about 41 (seen).
- Fractional positions lie between known ones, which is easier than going outside the range. Then train briefly on long text. Meta extended LLaMA from 2,048 to 32,768 with about 1,000 steps.
- Problem: it also squeezes fast pairs. Neighbors go from 60 to 30 deg apart (crowded, fine details hurt). At 4,096 to 128,000 the factor is about 32 and neighbors are under 2 deg apart.

### Approach 3: NTK-aware scaling
- From the open-source community (name from Neural Tangent Kernel, not needed to understand). Squeeze slow pairs a lot and fast pairs little by enlarging the RoPE base.
- 4,096 to 8,192: base 10,000 becomes a bit over 20,000; slowest pairs turn about half as fast, fastest unchanged.
- Pro: fast pairs almost intact; works fairly well even without extra training.
- Con: changes all pairs smoothly without checking real need; some middle pairs still hit unseen angles.

### Approach 4: YaRN (Yet another RoPE extensioN)
**Part 1: treat each pair by speed.** Ask how many full circles the pair completed in training.
- Fast pairs (many circles): untouched. Slow pairs (under 1 circle): fully squeezed like PI. Middle: partly squeezed, more for slower ones.
- Paper default: more than 32 circles untouched, fewer than 1 fully squeezed.
- Example 4,096 to 8,192:

| Pair | Circles in training | Action | Neighbors apart | Last position angle |
|---|---|---|---|---|
| Fast | about 680 | Untouched | 60 deg | Any, all seen |
| Slow | about 0.11 | Divide by 2 | 0.005 deg | about 41 deg |

- This per-pair idea first appeared as NTK-by-parts.

**Part 2: keep attention sharp.** More tokens flatten attention. YaRN multiplies attention scores by a number slightly above 1 (before turning scores into weights that sum to 1), growing slowly with the scale factor.

- Pros: sharp details plus no unseen angles; paper reports about 10x fewer tokens and 2.5x fewer steps than earlier methods; used to reach 128,000 tokens; used by Qwen and DeepSeek.
- Cons: extra settings (where fast ends and slow starts); slightly worse on very short text, so some systems enable it only for long inputs.

### Comparison

| Approach | Slow pairs | Fast pairs | Extra training | Long-text quality |
|---|---|---|---|---|
| Bigger positions | Unknown angles | Fine | Helps very slowly | Poor |
| Position Interpolation | Squeezed into known range | Squeezed, crowded | Short | Good |
| NTK-aware | Mostly fixed | Almost unchanged | Works even without | Good |
| YaRN | Squeezed into known range | Untouched | Very short | Usually best |

## Diagram(s)

### Evolution of approaches
```mermaid
flowchart TD
    A["Trained on 4,096 tokens"] --> B["Longer input: slow pairs<br/>reach unseen angles"]
    B --> C["Bigger positions<br/>poor quality"]
    B --> D["Position Interpolation<br/>divide all positions"]
    D -->|"crowds fast pairs"| E["NTK-aware scaling<br/>bigger RoPE base"]
    E -->|"not per-pair"| F["YaRN<br/>per-pair squeeze<br/>plus attention scaling"]
```

## Trade-offs & Pitfalls
- PI crowds fast pairs, worse at large factors.
- NTK-aware can leave middle pairs in unseen angles.
- YaRN needs tuning and can slightly hurt short text.
- A larger window does not mean full use: a model may accept 128,000 tokens yet miss facts in the middle ("lost in the middle"). Test on your own long inputs.

## Key Takeaways
- Context extension means changing position counting, then a little long-text training.
- Failure cause: slow RoPE pairs reach angles never seen in training.
- PI divides positions by new/old length; simple, good for small jumps, but crowds fast pairs.
- NTK-aware raises the RoPE base; fast pairs stay, works even without training.
- YaRN leaves fast pairs, squeezes slow ones, partly squeezes middle ones, and rescales attention scores.
- YaRN is the most common choice (Qwen, DeepSeek) and reaches 128,000 tokens.
