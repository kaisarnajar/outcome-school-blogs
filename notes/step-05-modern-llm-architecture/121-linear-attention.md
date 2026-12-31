# How does Linear Attention work?

> **Step 5: Modern LLM Architecture** · ⏱️ 18 min read · [Read original](https://outcomeschool.com/blog/linear-attention)

## TL;DR
Linear Attention makes attention cost grow linearly with text length instead of quadratically. It replaces softmax with a positive feature map, which lets us regroup the multiplication as $Q(K^TV)$: keys and values are first squeezed into a fixed-size $d \times d$ memory, and each query reads from it. During generation it acts like an RNN with a running memory instead of a growing KV Cache, at some cost in recall and sharpness.

## Key Concepts
- **Attention** — each word looks at other words to refine its meaning.
- **Query / Key / Value** — what a word looks for / what it offers (label) / the information it carries. Library analogy: question, book title, book content.
- **Quadratic cost** — the $N \times N$ score table; 10x longer text means 100x work.
- **Feature map $\phi$** — function applied separately to each query and key to make values positive; common choice $\phi(x)=\text{elu}(x)+1$.
- **S** — summary memory $\sum_j \phi(k_j)v_j$ (size $d \times d$). **z** — running total $\sum_j \phi(k_j)$ used for normalizing.
- **Causal attention** — a word sees only earlier words.
- **KV Cache** — stored keys and values of earlier words in normal attention; grows every step.

## How It Works
### Normal attention
1. Dot product of the query with every key (e.g. q=[1,2], k=[3,1]: 1*3+2*1=5).
2. Softmax turns scores into positive weights summing to 1 (e.g. [5,1,0] becomes about [0.98, 0.02, 0.01]).
3. Weighted mix of all values is the new word representation.

$$
\text{Attention}=\text{softmax}(QK^T)\,V
$$

### The quadratic problem
N words give an $N \times N$ table:
| Words N | Table size |
|---|---|
| 1,000 | 1,000,000 |
| 10,000 | 100,000,000 |
| 100,000 | 10,000,000,000 |

Slow and memory-hungry for long documents, chats, codebases. (Sliding Window Attention is another fix: look only at nearby words.)

### Key idea: regroup the multiplication
Introduced by the 2020 paper "Transformers are RNNs" (Katharopoulos et al.). Matrix multiplication can move brackets (not reorder):

$$
(QK^T)V = Q(K^TV)
$$

With N words and small vector size d (64 or 128):
- Left: builds $N \times N$ table (grows with text).
- Right: $K^TV$ is $d \times d$ (e.g. 64x64 = 4,096 numbers) regardless of text length. No word-to-word comparison; keys and values are summarized once, then each query reads from the summary.

Obstacle: softmax sits in the middle and works on whole rows, so brackets cannot move.

### Feature map
Softmax gave positive, normalized weights; Linear Attention keeps both without softmax. $\phi$ is applied to each query and key independently (no need to see a whole row):
- $\text{elu}(x)+1$ keeps positives roughly as they are and maps negatives to small positives in (0, 1).

$$
\text{similarity}(q,k)=\phi(q)\cdot\phi(k)
$$

### Putting it together
For query q:

$$
\text{output}=\frac{\phi(q)\,\sum_j \phi(k_j)v_j^T}{\phi(q)\cdot\sum_j \phi(k_j)}=\frac{\phi(q)\,S}{\phi(q)\cdot z}
$$

S and z depend only on keys and values, so they are computed once and reused for every query.
1. Apply $\phi$ to queries and keys.
2. Build S and z (cost about $N d^2$).
3. For each word compute $\phi(q)S / \phi(q)\cdot z$ (also $N d^2$).
Total about $N d^2$ vs $N^2 d$: linear in N.

### Running memory during generation
Causal generation updates one word at a time:
```
S = S + phi(k_t) x v_t     # write
z = z + phi(k_t)
output_t = (phi(q_t) x S) / (phi(q_t) . z)   # read
```
Analogy: a shopkeeper keeps a running daily total instead of every bill. Memory size is fixed and each new word costs the same time (normal attention: KV Cache grows, so the 100,000th word is far slower than the 10th). This is why it is "Transformers are RNNs": an RNN reads one word at a time with fixed-size memory. Training is still parallel like a Transformer, since all words are available at once.

### Code check
NumPy: Way 1 builds the $N \times N$ scores then mixes values and divides by row sums; Way 2 builds $S=\phi(K)^TV$ and $z$ first. `np.allclose` is True; shapes (4,4) vs (2,2). The loop version uses `np.outer(k, v)` to add into S one word at a time; S size never changes.

### Normal vs Linear
| Point | Normal | Linear |
|---|---|---|
| Scoring | softmax of dot products | dot of $\phi(q)$, $\phi(k)$ |
| Order | $(QK^T)V$ | $Q(K^TV)$ |
| Work growth | Quadratic | Linear |
| Memory in generation | KV Cache grows | Fixed $d \times d$ |
| Time per new word | Grows | Constant |
| Exact recall | Very good | Weaker |
| Language quality | Strong | Usually lower (basic form) |

## Diagram(s)
### Two groupings of the same product
```mermaid
flowchart LR
    subgraph NORM["Normal attention"]
        direction LR
        a1["Q x K^T<br/>N x N table"] --> a2["softmax"] --> a3["x V"]
    end
    subgraph LIN["Linear attention"]
        direction LR
        b1["phi applied to Q and K"] --> b2["S = phi(K)^T x V<br/>d x d memory"] --> b3["phi(Q) x S<br/>divide by phi(Q) . z"]
    end
```

### Running memory while generating
```mermaid
flowchart LR
    W1["word t"] -->|"write"| M["S and z<br/>fixed-size memory"]
    M -->|"read with phi(q_t)"| O["output t"]
    M -->|"updated"| W2["word t+1"]
```

## Trade-offs & Pitfalls
- **Fixed-size summary:** many words mix together and become hard to separate; exact recall (e.g. a phone number 50 pages back) is harder.
- **Less sharp focus:** softmax concentrates weight on the best match; the simple feature map spreads weight more evenly.
- **Never forgets:** S only accumulates, so old useless information occupies space.
- Basic form usually scores lower than normal attention on language tasks.

### Modern fixes
- **Forget step (decay and gates):** multiply memory by a number below 1 before adding; if learned from the current word it is a gate (RetNet, Gated Linear Attention).
- **Delta rule:** check what memory already says for this key and write only the difference (DeltaNet, Gated DeltaNet).
- **Hybrids:** many Linear layers plus a few normal attention layers for exact recall (Qwen3-Next: 3 Gated DeltaNet layers per 1 normal attention layer).

## FAQ
- Same output as normal attention? → No; softmax is replaced, focus is less sharp.
- Needs a KV Cache? → No; fixed $d \times d$ S plus running z.
- Trainable in parallel? → Yes; RNN-like only in generation.
- Used in modern LLMs? → Yes, mostly in hybrids.

## Key Takeaways
- Normal attention is quadratic because of the $N \times N$ score table.
- Linear Attention swaps softmax for $\phi(q)\cdot\phi(k)$ with positive $\phi$, e.g. $\text{elu}+1$.
- Regrouping to $Q(K^TV)$ builds a fixed $d \times d$ memory, giving cost linear in N.
- Generation uses a running memory (S, z): constant memory and time per token, no KV Cache.
- Parallel training plus RNN-style inference: "Transformers are RNNs".
- Costs: weaker exact recall, less sharp focus, no forgetting.
- Fixes: gates/decay, delta rule, and hybrid models (e.g. Qwen3-Next).
