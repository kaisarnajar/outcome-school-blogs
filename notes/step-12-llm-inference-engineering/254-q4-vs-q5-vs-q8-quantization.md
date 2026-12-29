# Q4 vs Q5 vs Q8: Which Quantization Should You Use?

> **Step 12: LLM Inference Engineering** · ⏱️ 12 min read · [Read original](https://outcomeschool.com/blog/q4-vs-q5-vs-q8-quantization)

## TL;DR
Q4, Q5 and Q8 store each model number in about 4, 5 and 8 bits: Q4 is smallest and fastest, Q8 is closest to the original. Start with Q4_K_M, move to Q5_K_M if memory is free, and use Q8 when quality matters more than memory and speed.

## Key Concepts
- **Quantization** — storing parameters with fewer bits to save memory, like rounding a price of 199.37 to 199 or 200. An 8B model is about 16 GB at 16-bit and about 5 GB at about 4 bits, so it can run on a normal laptop.
- **Levels** — bits set how many distinct values ("marks on a ruler") exist: Q4 = 16, Q5 = 32, Q8 = 256. More marks means each parameter moves less.
- **GGUF name** — in `Q4_K_M`, `Q4` means most parameters use 4 bits, `K` is the newer K-quants method (groups small blocks into bigger ones and stores step sizes in fewer bits), and `M` (medium) means some important parts get more bits. `S` (small) gives fewer parts extra bits. `Q8_0` is the simple method, 8 bits everywhere.

Below, Q4 means Q4_K_M, Q5 means Q5_K_M and Q8 means Q8_0.

## How It Works

### Rounding a number
Parameters: 0.42, -0.31, 0.07, -0.88, 0.65, 0.13.

1. Find the smallest (-0.88) and largest (0.65).
2. Split the range into equal steps. 4 bits give 16 marks and 15 steps: $(0.65 + 0.88)/15 = 0.102$.
3. Store only the nearest mark's position: for 0.42, $(0.42 + 0.88)/0.102 = 12.7$, so 13.
4. At run time, rebuild it: $13 \times 0.102 - 0.88 = 0.446$.

| Original | Q4 | Q5 | Q8 |
|---|---|---|---|
| 0.42 | 0.446 | 0.403 | 0.422 |
| -0.31 | -0.268 | -0.288 | -0.310 |
| 0.07 | 0.038 | 0.058 | 0.068 |
| -0.88 | -0.880 | -0.880 | -0.880 |
| 0.65 | 0.650 | 0.650 | 0.650 |
| 0.13 | 0.140 | 0.107 | 0.128 |

Biggest change: 0.042 (Q4), 0.023 (Q5), 0.002 (Q8). The extremes sit exactly on marks. Real GGUF files do this in small blocks and store a step size per block, so they use a bit more than 4, 5 or 8 bits per parameter.

### Size (Llama 3.1 8B on Hugging Face)

| Level | File size | Bits per parameter | Of original |
|---|---|---|---|
| Q4_K_M | 4.92 GB | 4.9 | about 31% |
| Q5_K_M | 5.73 GB | 5.7 | about 36% |
| Q8_0 | 8.54 GB | 8.5 | about 53% |
| FP16 | 16.1 GB | 16 | 100% |

Q5 is about 16% bigger than Q4, Q8 about 74% bigger. Running needs more than the file size, because the KV cache grows with conversation length.

### Quality
The author's test: SmolLM2 360M, parameters rounded in blocks of 32, loss (error in predicting the next token, lower is better) on 12 paragraphs.

```python
def quantize(weight, bits, block=32):
    rows = weight.reshape(-1, block)
    low, high = rows.min(1, keepdim=True).values, rows.max(1, keepdim=True).values
    scale = (high - low).clamp(min=1e-9) / (2 ** bits - 1)
    steps = ((rows - low) / scale).round()  # whole numbers from 0 to 2^bits - 1
    return (steps * scale + low).reshape(weight.shape)
```

| Bits | Avg parameter change | Loss | Loss increase |
|---|---|---|---|
| 16 | 0% | 2.862 | - |
| 8 | 0.5% | 2.865 | 0.1% |
| 6 | 2.0% | 2.883 | 0.7% |
| 5 | 4.1% | 2.906 | 1.5% |
| 4 | 8.4% | 3.019 | 5.5% |
| 3 | 18.1% | 3.750 | 31.0% |
| 2 | 42.5% | 10.259 | 258.5% (broken) |

Quality falls slowly down to 4 bits, then very fast, so Q4 is a common choice. Read the pattern, not the exact values: this is the simple method on a very small model. Bigger models usually lose less, and K-quants protect important parts.

### Speed
Each token requires reading all parameters from memory, and reading usually takes longer than computing, so smaller is faster. llama.cpp's published figures (Llama 3.1 8B, one machine):

| Level | Tokens per second |
|---|---|
| Q4_K_M | 71.9 |
| Q5_K_M | 67.2 |
| Q8_0 | 50.9 |
| FP16 | 29.2 |

Q4 is about 1.4 times faster than Q8; Q5 is only about 7% slower than Q4. Order usually holds across machines. A model that does not fit in GPU memory runs partly on the CPU and slows a lot, so a Q4 that fits is much faster than a Q8 that does not.

## Diagram(s)

### Choosing a level
```mermaid
flowchart TD
    A["Pick the biggest model that fits at Q4_K_M"] --> B{"Task sensitive and memory enough for Q8?"}
    B -->|"yes"| C["Q8_0"]
    B -->|"no"| D{"1 to 2 GB still free, or Q4 making mistakes?"}
    D -->|"yes"| E["Q5_K_M"]
    D -->|"no"| F["Stay on Q4_K_M"]
```

### Testing on your own task
Run 30 to 50 real application questions on each level and count correct answers. If Q4 matches Q8, use Q4; otherwise move up one level and retest. With Ollama (`--verbose` prints tokens per second):

```bash
ollama pull qwen2.5:7b-instruct-q4_K_M   # likewise q5_K_M and q8_0
ollama run qwen2.5:7b-instruct-q4_K_M --verbose
```

## Trade-offs & Pitfalls

| Level | Quality loss | Best for |
|---|---|---|
| Q4_K_M | Small, visible on hard tasks | Default: chat, summaries, simple questions, laptops, long context |
| Q5_K_M | Smaller | Some free memory, or Q4 mistakes |
| Q8_0 | Very little | Code, math, strict formats, evaluation |

- **Below Q4** (Q3, Q2): only when nothing else fits.
- **Bigger model vs more bits:** with 8 GB free, an 8B at Q4_K_M usually beats a 3B at Q8_0, since it has learned more.

## Key Takeaways
- Q4/Q5/Q8 give 16, 32 and 256 values per block.
- Quality degrades gently to 4 bits, then collapses.
- Fit the biggest model at Q4_K_M first, then spend spare memory on bits.
- Decide by testing on your own questions.
