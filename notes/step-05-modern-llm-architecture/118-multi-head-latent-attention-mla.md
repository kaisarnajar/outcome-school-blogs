# How does Multi-Head Latent Attention work?

> **Step 5: Modern LLM Architecture** · ⏱️ 17 min read · [Read original](https://outcomeschool.com/blog/multi-head-latent-attention-mla)

## TL;DR
Multi-Head Latent Attention (MLA) caches one small compressed latent vector per token instead of full keys and values for every head, and rebuilds per-head K and V from it when needed. This makes the generation-time KV cache many times smaller (about 57x in DeepSeek-V2) while keeping MHA-level quality, because every head still gets its own distinct keys and values. A weight-merging trick keeps it fast, and decoupled RoPE keeps position information compatible with that trick.

## Key Concepts
- **Attention** — each token looks at earlier tokens; Query (what am I looking for), Key (label: what do I contain), Value (information given if picked). Query is matched against keys, values are mixed by score.
- **MHA** — many heads in parallel, each with own Q, K, V; results joined.
- **KV cache** — stored keys and values of past tokens so they are not recomputed; the model's "notebook".
- **MQA** — all heads share one K and one V; own queries kept. Small cache, lower quality.
- **GQA** — heads split into groups, each group shares one K and V (e.g. 32 heads in 8 groups). Better quality than MQA.
- **Latent vector (c)** — small compressed per-token vector (e.g. 512 numbers) from which K and V are rebuilt.
- **Down-projection / up-projection** — learned matrices that shrink a big vector to a small one / expand it back.
- **Absorbing the weight** — merging an up-projection into an adjacent matrix ahead of time.
- **RoPE** — rotary position embedding; rotates Q and K by a position-dependent angle.
- **Decoupled RoPE** — separate content part (no rotation) and small shared position key (rotated).

## How It Works
### Why the KV cache is a problem
Generation is one token at a time; each new token needs all earlier K and V, so they are cached. Cache size:

$$
\text{KV cache} = 2 \times \text{heads} \times \text{head size} \times \text{layers} \times \text{tokens}
$$

DeepSeek-V2 (introduced MLA): 128 heads, head size 128, 60 layers. Per token per layer under MHA: 2 x 128 x 128 = 32,768 numbers. Times 60 layers, thousands of tokens, many users, this fills limited and expensive GPU memory, so fewer users and shorter texts. The KV cache is the main bottleneck.

### Earlier fixes: MQA and GQA
MQA and GQA save memory by throwing away K/V and making heads share them. Sharing reduces head diversity, so quality can drop. MLA instead compresses: every head keeps its own different K and V, all rebuilt from the same small summary. Analogy: take a short summary of a lecture, rebuild detail from it later.

### MLA step by step
Token vector $h$:
1. **Down-project**: $c = W_{down} h$ (c is small, e.g. 512 numbers).
2. **Cache only c** (not K and V).
3. **Up-project when needed**: keys for all heads $= W_{up\_key}\, c$, values for all heads $= W_{up\_value}\, c$. Each head gets its own part.
4. **Normal attention** with queries, exactly as MHA.

Big K and V exist only momentarily during computation. All three matrices are learned in training, so the model learns what to keep and how to rebuild. DeepSeek-V2 also compresses queries similarly; this does not shrink the KV cache (queries are not cached), it only saves training memory.

### Memory saved (DeepSeek-V2, per token per layer)
- MHA: 2 x 128 x 128 = 32,768 numbers.
- MLA: 512 (latent) + 64 (position key) = 576 numbers, about 57x fewer.
- Paper: cache equals GQA with only 2.25 groups, but quality is stronger than MHA in their tests.
- Versus DeepSeek 67B: KV cache reduced 93.3%, max generation speed up 5.76x.

### Merging the weights
Worry: rebuilding K and V from c for every earlier token each step costs extra work. Solution, for keys:

$$
\text{score} = q \cdot (W_{up\_key}\, c) = (q\, W_{up\_key}) \cdot c
$$

$W_{up\_key}$ moves to the query side, and since the query comes from a weight matrix, it merges into that matrix ahead of time (absorbing the weight). Likewise $W_{up\_value}$ merges into the output matrix after attention. At inference the model never builds full K and V; it works directly on latents.

### The position problem and decoupled RoPE
RoPE rotates Q and K by a position-dependent angle. That rotation sits between the query and $W_{up\_key}$ and changes per position, so the matrix cannot be absorbed; the merging trick breaks. Fix, split into two parts:
- **Content part**: normal K and Q from the latent, no rotation, so merging still works.
- **Position part**: small extra key of 64 numbers carrying the rotation, shared by all heads and cached next to the latent; each head also gets a small rotated extra query part.

Per head, content and position parts are concatenated before scoring: key = [content key | shared rotated position key], query = [content query | rotated position query]. Hence cache = 512 + 64 = 576.

### MLA in code (simplified, RoPE omitted)
```python
class SimpleMLA(nn.Module):
    def __init__(self, d_model=4096, n_heads=32, d_head=128, d_latent=512):
        super().__init__()
        self.down = nn.Linear(d_model, d_latent)
        self.up_k = nn.Linear(d_latent, n_heads * d_head)
        self.up_v = nn.Linear(d_latent, n_heads * d_head)
        self.q    = nn.Linear(d_model, n_heads * d_head)

    def forward(self, h, cache):
        c = self.down(h)
        cache.append(c)                 # save ONLY the latent
        all_c = torch.cat(cache, dim=1)
        k = self.up_k(all_c); v = self.up_v(all_c)
        return attention(self.q(h), k, v)
```
`down` squeezes 4096 to 512; `cache.append(c)` is where memory is saved. Real fast implementations use the merging trick instead of building full K and V.

### MHA vs MQA vs GQA vs MLA
| Method | Cached per token per layer | KV cache | Own K, V per head? | Quality |
|---|---|---|---|---|
| MHA | K and V for every head | Very large | Yes | High |
| MQA | One shared K and V | Very small | No | Lower |
| GQA | One K and V per group | Medium | Shared within group | Close to MHA |
| MLA | Small latent + small position key | Very small | Yes, rebuilt from latent | Matches or beats MHA in DeepSeek tests |

## Diagram(s)
### MLA data flow
```mermaid
flowchart TD
    H["Token vector h (big)"] --> D["W_down (compress)"]
    D --> C["Latent c (cached, e.g. 512)"]
    P["Shared position key (64, rotated, cached)"]
    C --> UK["W_up_key"]
    C --> UV["W_up_value"]
    UK --> K["Keys for all heads"]
    UV --> V["Values for all heads"]
    K --> A["Normal multi-head attention"]
    V --> A
    P --> A
```

### Why merging works
```mermaid
flowchart LR
    A["score = q . (W_up_key x c)"] --> B["= (q x W_up_key) . c"]
    B --> C["Absorb W_up_key into query matrix ahead of time"]
    C --> D["RoPE rotation in between breaks this"]
    D --> E["Decoupled RoPE: content part unrotated + separate position key"]
```

## Trade-offs & Pitfalls
- Works well for long texts, many concurrent users (lower cost per user), and large models (bigger cache problem, bigger saving).
- More complex: extra matrices, merging trick, decoupled RoPE; harder than GQA.
- Extra math per step from the compressed form; worth it since generation is usually memory-bound.
- Needs inference-engine support; several support it, not all.
- Hard to add later: best trained with MLA from the start; converting an existing model needs extra work.

## FAQ
- Lowers quality? → No; matches or beats MHA in DeepSeek tests since heads are not forced to share K and V.
- Compresses queries too? → Yes in DeepSeek-V2, but only saves training memory.
- Add to a trained model? → Not easily; train with MLA from the start.
- Which models? → DeepSeek-V2 (2024), DeepSeek-V3, DeepSeek-R1; V2 caches 576 vs 32,768 numbers.

## Key Takeaways
- The KV cache is the inference memory bottleneck of MHA.
- MQA and GQA share K and V (lose diversity); MLA compresses them (keeps per-head diversity).
- Only a small latent c per token is cached; K and V are rebuilt by up-projections.
- DeepSeek-V2 caches 576 numbers per token per layer vs 32,768 for MHA, about 57x less.
- Absorbing W_up_key into the query matrix and W_up_value into the output matrix avoids rebuilding full K and V at inference.
- RoPE breaks absorption, so decoupled RoPE adds a shared 64-number rotated position key.
- Trade-off: complexity and tooling support in exchange for a huge memory saving.
