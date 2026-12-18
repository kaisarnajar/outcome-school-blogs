# How does Mamba work?

> **Step 5: Modern LLM Architecture** · ⏱️ 18 min read · [Read original](https://outcomeschool.com/blog/mamba)

## TL;DR
Mamba is a selective State Space Model: it reads one word at a time and updates a fixed-size hidden state, deciding per word what to remember or forget. Work grows linearly with text length and there is no growing KV Cache. A hardware-aware algorithm (parallel scan, fast SRAM, recomputation) keeps training fast on GPUs.

## Key Concepts
- **Quadratic growth (Transformer)** — attention compares every word with earlier ones: 10 words ~ 100 comparisons, 1,000 ~ 1,000,000, 100,000 ~ 10,000,000,000. 10x longer text means 100x work. The KV Cache also grows with every word.
- **RNN** — reads one word, updates a fixed-size memory. Linear growth, but slow to train (each step needs the previous one, so no GPU parallelism) and poor at far-back memory.
- **SSM (State Space Model)** — keeps a hidden state (summary of everything seen) updated by a fixed rule; an RNN with a clean mathematical update. Comes from control systems.
- **Hidden state** — the one-page notebook; same size regardless of length.
- **A, B, C** — A fades old notes, B writes the new word, C reads notes to produce output.
- **Delta (Δ)** — step size used to convert the continuous SSM into step-by-step form (discretization).
- **S4** — older SSM with fixed A, B, C, rewritten as one convolution for parallel training.
- **S6 / selective SSM** — Mamba; B, C, delta computed from each word.

## How It Works
### SSM update

$$
h_t = A\,h_{t-1} + B\,x_t, \qquad y_t = C\,h_t
$$

$x_t$ current word, $h_{t-1}$ old notebook, $h_t$ updated notebook, $y_t$ output. Example with A = 0.5, B = 1, C = 1, start h = 0:
- x=4: h=4, y=4
- x=2: h=0.5*4+2=4, y=4
- x=0: h=2, y=2
- x=0: h=1, y=1

Old values fade (4, 2, 1); A controls fade speed.

### Problem with old SSMs
Fixed A, B, C meant S4 could use a convolution and train in parallel, but every word was treated the same. In "The password is 7391. um, uh, so, like... What was the password?" the filler fades the password out at the same rate. It cannot choose by content.

### Selection in Mamba
Mamba (Dec 2023, Albert Gu and Tri Dao, "Mamba: Linear-Time Sequence Modeling with Selective State Spaces") computes B, C, delta fresh from each word.
- **Delta large** — focus on current word, erase old notes, write strongly ("important").
- **Delta small** — mostly ignore the word, keep old notes ("filler").
- **B** — what to write; **C** — what to read from notes.
- A stays fixed, but combined with delta in discretization, so actual fading still varies per word.

Password example: "password" and "7391" get large delta (written strongly); um/uh/like get small delta (notes unchanged); at the question, C reads "7391". Result: RNN-like fixed memory plus content-based choice like attention.

### Fast training (hardware-aware algorithm)
Since B, C, delta vary, the convolution trick no longer works and it looks RNN-like again. Three ideas fix this:
1. **Parallel scan** — "multiply and add" updates can be grouped. Summing 8 numbers takes 3 rounds instead of 7 (4 pair-sums, then 2, then 1, result 36). A scan also keeps every running total.
2. **Keep work in fast memory** — load inputs into fast SRAM, do all updates there, write only final outputs to slower HBM (kernel fusion: many steps in one GPU program). Same SRAM/HBM idea as Flash Attention.
3. **Recompute instead of store** — recalculate in-between values during backward learning to save memory.

### The Mamba block
Model = stack of identical Mamba blocks (no attention).
- Main path: Linear (expand) -> short Conv1d (mixes with a few preceding words) -> SiLU -> Selective SSM.
- Gate path: Linear (expand) -> SiLU.
- Multiply the two (gate controls how much SSM output passes), then Linear (shrink) to original size.

### Code idea
Tiny selective scan: delta = 0.01 if |x| < 1 else 2.0; a_bar = exp(delta * a) with a = -1; h = a_bar*h + (1-a_bar)*b*x. Input [5, 0.1, 0.2, 0.1, 0.3] prints [4.323, 4.281, 4.241, 4.199, 4.161]: 5 is written strongly, small values barely change memory. With one fixed delta, the small values would pull memory away from 5. Big delta -> a_bar near 0 (erase old, write new); small delta -> a_bar near 1 (keep old).

### Transformer vs Mamba
| Point | Transformer | Mamba |
|---|---|---|
| Core idea | Attention over all earlier words | Selective SSM, fixed memory updated per word |
| Work vs length | Quadratic (10x text ~ 100x work) | Linear (10x text ~ 10x work) |
| Generation memory | Grows (KV Cache) | Fixed |
| Speed per new word | Slows as text grows | Constant |
| GPU training | Fast, fully parallel | Fast, via parallel scan |
| Exact copying from far back | Very good | Weaker (compressed notes) |

Paper reports about 5x faster generation than a similar-size Transformer, and a 3B-parameter Mamba matching Transformers twice its size on language modeling.

## Diagram(s)
### Mamba block
```mermaid
flowchart TD
    I["Input"] --> L1["Linear (expand)"]
    I --> L2["Linear (expand)"]
    L1 --> C["Conv1d (short)"]
    C --> S1["SiLU"]
    S1 --> SSM["Selective SSM"]
    L2 --> S2["SiLU (gate)"]
    SSM --> M["Multiply"]
    S2 --> M
    M --> L3["Linear (shrink)"]
    L3 --> O["Output"]
```

### Selection per word
```mermaid
flowchart LR
    W["Current word"] --> D["Compute B, C, delta"]
    D -->|"delta large"| W1["Erase old notes<br/>write word strongly"]
    D -->|"delta small"| W2["Skip word<br/>keep old notes"]
    W1 --> H["Hidden state"]
    W2 --> H
```

## Trade-offs & Pitfalls
- **Works well**: very long sequences (long documents, audio, DNA; paper shows gains up to a million steps) and fast generation with small fixed memory.
- **Exact recall from far back is weak**: fixed-size notebook compresses everything, so copying a long phone book exactly can lose details; a Transformer keeps every word.
- **Question unknown in advance**: Mamba decides what to keep before seeing a final question, so skipped information is gone.
- Hence hybrids: mostly Mamba layers plus a few attention layers (e.g. Jamba from AI21 Labs).

## Key Takeaways
- Transformers have quadratic attention cost and a growing KV Cache; Mamba has linear cost and fixed memory.
- An SSM is an RNN-like model with update h = A h + B x, output y = C h.
- Old SSMs (S4) had fixed A, B, C so they could not choose what to remember.
- Mamba makes B, C, delta depend on the current word; delta controls remember vs ignore.
- Training stays fast through parallel scan, SRAM kernel fusion, and recomputation.
- The Mamba block has no attention: expand, conv, SiLU, selective SSM, gated by a SiLU path, then shrink.
- Weakness is exact long-range recall, so hybrids with attention are common.
- Mamba was introduced by Albert Gu and Tri Dao in December 2023.

## FAQ
- **Does Mamba use attention?** No; stacked blocks with a selective SSM and fixed-size hidden state.
- **Does it need a KV Cache?** No; memory does not grow and per-word speed stays constant.
- **S4 vs Mamba?** S4 has fixed A, B, C (same for every word); Mamba (S6) computes B, C, delta from the word.
- **Is Mamba an RNN?** Like one (one word at a time, fixed memory, linear work) but trains fast via parallel scan and picks what to remember by content.
