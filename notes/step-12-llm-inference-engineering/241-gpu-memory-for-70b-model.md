# How Much GPU Memory Does a 70B Model Need?

> **Step 12: LLM Inference Engineering** · ⏱️ 12 min read · [Read original](https://outcomeschool.com/blog/gpu-memory-for-70b-model)

## TL;DR
A 70B model's weights need about 141 GB at 16-bit, 75 GB at 8-bit and 43 GB at 4-bit. Add the KV cache and engine overhead, and a 4-bit 70B needs around 50 GB for one user. Context length and number of users can matter more than model size.

## Key Concepts
- **Weights** — learned parameters; fixed size.
- **KV cache** — stored Key and Value of every token read, in every layer; grows with tokens and users.
- **Extra memory** — temporary calculations and the engine software.
- **Quantization** — fewer bits per number: smaller model, some quality loss (small at 8-bit, growing with fewer bits).

## How It Works

### Total

$$
\text{Total} = \text{Weights} + \text{KV cache} + \text{Extra}
$$

Desk analogy: textbooks (weights), a thickening notebook (KV cache), room to move your hands (extra). Counting only the weights is the common mistake, and the model then fails to run.

### Part 1: Weights

$$
\text{Weight memory (bytes)} = \frac{\text{parameters} \times \text{bits per parameter}}{8}
$$

Llama 3.3 70B has 70.6 billion parameters, 16 bits each by default: $70.6 \times 2 = 141.2$ GB. The real Hugging Face files total 141.1 GB. That does not fit on most GPUs, hence quantization. Real file sizes:

| Format | Bits per parameter | Weights |
|---|---|---|
| FP16 | 16 | 141.1 GB |
| Q8_0 | about 8.5 | 75.0 GB |
| Q5_K_M | about 5.7 | 50.0 GB |
| Q4_K_M | about 4.8 | 42.5 GB |

**Q4 is not exactly 4 bits.** Q4_K_M keeps some important parts at more bits and stores scaling numbers. A 4-bit estimate gives 35 GB, over 7 GB short of the real file.

### Part 2: KV cache

$$
\text{KV per token} = 2 \times \text{layers} \times \text{KV heads} \times \text{head size} \times \text{bytes per number}
$$

The 2 is for Key and Value; the model values come from `config.json`. For Llama 3.3 70B (80 layers, 8 KV heads, head size 128, 2 bytes):

$$
2 \times 80 \times 8 \times 128 \times 2 = 327{,}680 \text{ bytes} \approx 0.33 \text{ MB per token}
$$

Every user needs a separate cache:

| Context tokens | 1 user | 10 users |
|---|---|---|
| 8,192 | 2.7 GB | 26.8 GB |
| 32,768 | 10.7 GB | 107.4 GB |
| 131,072 (full) | 42.9 GB | 429.5 GB |

At full context, one user's cache exceeds the Q4_K_M weights.

### Part 3: Extra memory
Covers temporary results, CUDA libraries and small gaps between memory blocks. No exact formula (depends on engine and settings): start with **10% of weight size**, then measure with `nvidia-smi`.

**vLLM caveat:** it takes most of the GPU by default and uses the free part for KV cache, so `nvidia-smi` shows what vLLM took, not the minimum needed. Its startup logs show weight and KV cache sizes separately.

### Calculator

```python
def gpu_memory_gb(params, bits, layers, kv_heads, head_dim, tokens, users=1):
    weights = params * bits / 8
    kv_per_token = 2 * layers * kv_heads * head_dim * 2  # 2 bytes per number
    kv_cache = kv_per_token * tokens * users
    extra = 0.10 * weights
    return weights / 1e9, kv_cache / 1e9, (weights + kv_cache + extra) / 1e9
```

With 70.6e9 parameters, 8,192 tokens, one user (weights here are computed from the rounded bits, so differ slightly from file sizes):

| Format | Weights | KV cache | Total | GPUs that can hold it |
|---|---|---|---|---|
| FP16 | 141.2 GB | 2.7 GB | 158.0 GB | 2 x 80 GB (very tight) or 1 x 192 GB |
| Q8_0 | 75.0 GB | 2.7 GB | 85.2 GB | 1 x 96 GB or 2 x 48 GB |
| Q5_K_M | 50.3 GB | 2.7 GB | 58.0 GB | 1 x 80 GB or 3 x 24 GB |
| Q4_K_M | 42.4 GB | 2.7 GB | 49.3 GB | 1 x 80 GB or 2 x 24 GB (very tight) |

With **10 users** on Q4_K_M, the KV cache becomes 26.8 GB and the total 73.4 GB (from 49.3 GB). For another model, change the values per its `config.json`.

### Multi-GPU notes
- The model is split across GPUs; each needs its own extra memory, so do not plan to fill them completely.
- llama.cpp can split across 3 GPUs. vLLM tensor parallelism needs a GPU count that divides the attention heads equally (2, 4, 8).
- Note on 2 x 24 GB for Q4_K_M: the 49.3 GB total is above a plain 48 GB. It only fits if each card is counted as 24 GiB (about 25.8 GB, so 51.5 GB for two), which leaves almost no room. The blog does not spell this out.
- A single 24 GB gaming GPU cannot hold Q4_K_M: the weights alone are 42.5 GB.

## Diagram(s)
### When it does not fit
```mermaid
flowchart TD
    F{"Model does not fit?"}
    F --> A["Reduce context length"]
    F --> B["Smaller quantization"]
    F --> C["Split across GPUs"]
    F --> D["Offload some layers to CPU"]
    F --> S["Use a smaller model"]
```

## Trade-offs & Pitfalls
| Option | Detail |
|---|---|
| Shorter context | If you need 4,096 tokens, do not reserve 131,072 |
| Smaller quantization | Q8_0 to Q4_K_M saves about 32 GB, at some quality cost |
| Split across GPUs | vLLM: `--tensor-parallel-size 2` |
| CPU offload | llama.cpp `--n-gpu-layers` sets layers kept on the GPU; runs, but much slower (CPU memory is slow) |
| Smaller model | 8B at Q4_K_M needs about 5 GB for weights; enough if it does the task well |

Before renting or buying a GPU, write down **bits per parameter, maximum tokens, and concurrent users**. These give the memory need for any model.

## Key Takeaways
- VRAM = weights + KV cache + extra.
- 70B weights: about 141 GB FP16, 75 GB Q8_0, 42.5 GB Q4_K_M.
- Q4_K_M total: about 49 GB for 1 user, 73 GB for 10 (8,192 tokens each).
- Context length and user count can outweigh model size.
