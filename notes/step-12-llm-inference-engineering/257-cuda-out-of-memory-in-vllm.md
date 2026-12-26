# How Do You Fix CUDA Out of Memory in vLLM?

> **Step 12: LLM Inference Engineering** · ⏱️ 13 min read · [Read original](https://outcomeschool.com/blog/cuda-out-of-memory-in-vllm)

## TL;DR
First find **when** the error appears, because the fix depends on the moment: loading weights, creating the KV cache, warmup, or serving. Most cases are solved by freeing the GPU from other programs, lowering `--max-model-len`, using a quantized model, or splitting the model across GPUs.

## Key Concepts
- **CUDA out of memory** — a program asked for GPU memory that was not free.
- **KV cache** — the model's stored work for tokens already read. It has no fixed size: vLLM gives it all the memory left over.
- **CUDA graphs** — recorded GPU steps for different numbers of requests, replayed to generate faster.
- **Preemption** — when the KV cache is full, vLLM stops some running requests and recalculates them later.

## How It Works

### Where the memory goes
A recent vLLM fills the GPU in this order: weights (fixed size), temporary calculation memory, CUDA graphs, then the KV cache with whatever is left. So `nvidia-smi` showing an almost full GPU while vLLM runs is normal, not an error.

### Step 1: Check who is using the GPU
- Run `nvidia-smi`. An old vLLM process or a notebook often still holds memory: with 14 GB of 24 GB in use, an 8B model at 16-bit (about 16 GB) cannot load.
- Stop your own process with `kill <PID>`. On a shared machine, check whose it is first.
- Or use another free GPU: `CUDA_VISIBLE_DEVICES=1 vllm serve ...` (counting starts at 0, so this is the second GPU).

### Step 2: Find when the error comes
Read the last log lines before the error.

| When | Meaning | Case |
|---|---|---|
| Loading the weights | Model too big for the GPU | 1 |
| Creating the KV cache | Model fits, too little memory left | 2 |
| Warmup or graph capture | Temporary memory or CUDA graphs do not fit | 3 |
| After the server started | Something took more memory later | 4 |

### Case 1: Loading the model

$$
\text{Weights (GB)} = \frac{\text{Parameters (billions)} \times \text{Bits per parameter}}{8}
$$

At 16-bit, 8B needs 16 GB and 70B needs 140 GB. If that exceeds the GPU, a shorter context or fewer requests will not help. Instead:

1. **Quantized model:** 4-bit takes about one fourth of the memory. Pass a ready AWQ or GPTQ model name, e.g. `vllm serve Qwen/Qwen2.5-7B-Instruct-AWQ`; the format is read from its config.
2. **Split across GPUs:** `--tensor-parallel-size 2` puts half the weights on each of two GPUs.
3. **Smaller model:** the simplest fix if it does the task well.

### Case 2: Creating the KV cache
Typical error: `To serve at least one request with the model's max seq len (131072), (16.0 GiB KV cache is needed...)`. For Llama 3.1 8B on a 24 GB GPU:

- One full request: 131,072 tokens $\times$ 128 KiB = **16 GiB**.
- Available: 24 - 15 (weights) - 1.5 (engine) = **7.5 GiB**, so not even one full request fits and vLLM refuses to start.

**Fix:** `--max-model-len 8192` (prompt plus answer). One request then needs 1 GiB, so about 7 fit at once. Choose the value for your application, since longer requests are rejected. `--max-model-len auto` uses the full length if it fits, otherwise the largest that does.

To calculate it beforehand, with values from the model's `config.json`:

$$
\text{Max length} = \frac{\text{GPU} - \text{Weights} - \text{Engine}}{2 \times \text{layers} \times \text{KV heads} \times \text{head dim} \times 2 \text{ bytes}}
$$

With 24, 14.96 and 1.5 GiB, 32 layers, 8 KV heads and head size 128, this gives **61,767** tokens, close to the error's estimate of 61,000. A negative result means the weights do not fit: go to Case 1.

**`No available memory for the cache blocks`** is different: weights and temporary memory used everything, so a shorter length will not help. Use the Case 1 fixes, or raise `--gpu-memory-utilization` if you had set it low.

### Case 3: Warmup
vLLM runs sample inputs and records CUDA graphs, and both need memory.

1. Lower `--max-num-seqs` (e.g. 32), the maximum requests per step: less temporary memory and fewer graphs.
2. `--enforce-eager` turns CUDA graphs off. It saves memory but can slow generation, so try the others first.
3. Older versions reserve the KV cache before the warmup: set `--gpu-memory-utilization` lower (e.g. 0.85), or upgrade.
4. Image models: `--limit-mm-per-prompt '{"image": 1}'`, or 0 if you send only text.

### Case 4: While serving
Too many requests usually do not cause this: new ones wait and some are preempted, so the server slows down but does not crash. Check first whether **another program** (a second model, an embedding model, a notebook) took memory after startup, because vLLM measures free memory only once, at the start. Leave room for it: `--gpu-memory-utilization 0.8` caps vLLM at 80%.

## Diagram(s)

### Which fix for which moment
```mermaid
flowchart TD
    A["CUDA out of memory"] --> B["nvidia-smi: stop your old processes"]
    B --> C{"When does it come?"}
    C -->|"loading weights"| D["Quantize, split across GPUs,<br/>or use a smaller model"]
    C -->|"creating KV cache"| E["Lower max-model-len"]
    C -->|"warmup"| F["Lower max-num-seqs,<br/>enforce-eager last"]
    C -->|"while serving"| G["Find the other program,<br/>lower gpu-memory-utilization"]
```

## Trade-offs & Pitfalls

### What `--gpu-memory-utilization` really does
It is the maximum share of GPU memory this server may use, covering weights, temporary memory and KV cache.

- **Higher** gives the KV cache more: helps Case 2.
- **Lower** leaves more outside it: helps Case 4, and Case 3 on older versions. In Case 2 it makes things **worse**.
- Per the blog, the default is 1.0 with a built-in safe gap in recent versions on NVIDIA GPUs, and was around 0.9 before. If vLLM is alone on the GPU, leave it unset.

### Order to try the fixes
1. Check `nvidia-smi` and stop old processes.
2. Compare weights with GPU memory; quantize or add GPUs if they do not fit.
3. Set `--max-model-len` to what the application needs.
4. Reduce `--max-num-seqs`.
5. Lower `--gpu-memory-utilization` if the GPU is shared, or for warmup errors on older versions.
6. Use `--enforce-eager` last.

Then read the log line `Maximum concurrency for 8,192 tokens per request`: it shows how many full-length requests fit at once.

## Key Takeaways
- Find the moment of the error first; each moment has its own fix.
- A nearly full GPU under vLLM is normal: the KV cache takes all leftover memory.
- Llama 3.1 8B fails on 24 GB by default because one 131,072-token request needs 16 GiB of KV cache.
- Lowering `--gpu-memory-utilization` is not a universal fix.
- Too many requests cause waiting and preemption, not usually a crash.
