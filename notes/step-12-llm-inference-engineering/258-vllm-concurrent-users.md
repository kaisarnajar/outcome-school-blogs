# How Many Users Can One GPU Serve with vLLM?

> **Step 12: LLM Inference Engineering** · ⏱️ 13 min read · [Read original](https://outcomeschool.com/blog/vllm-concurrent-users)

## TL;DR
One GPU can serve from a few to a few hundred concurrent requests with vLLM, depending mainly on free KV cache memory and tokens per request. Per-user speed sets a second limit, and the smaller of the two wins. An 80 GB GPU with an 8B model at 16-bit holds about 58 requests of 8,000 tokens, or 232 of 2,000.

## Key Concepts
- **Online users** — people with the app open.
- **Active requests** — requests the GPU is working on now. The GPU limit applies to these: 1,000 online users may mean only 100 active requests, since reading and typing cost no GPU work.
- **Continuous batching** — one token is generated for all active requests per step, and a finished request is replaced at the next step without waiting for the whole group.
- **PagedAttention** — the KV cache is split into small blocks, handed to a request only when needed, so little memory is wasted.
- **KV cache** — the model's stored work for every token already read; each active request needs its own.

Restaurant analogy: tables are KV cache memory, the kitchen is compute. Full tables block new guests; a slow kitchen delays everyone.

## How It Works

### Limit 1: GPU memory

$$
\text{Active requests} = \frac{\text{Free memory for KV cache}}{\text{KV cache per request}}
$$

Llama 3.1 8B at 16-bit, 80 GB GPU, 8,000 tokens per request (prompt plus answer):

1. Weights: 8.03 billion $\times$ 2 bytes = 16.1 GB.
2. Keep about 3 GB for the engine: $80 - 16.1 - 3 = 60.9$ GB free.
3. KV per token: $2 \times 32 \times 8 \times 128 \times 2 = 131{,}072$ bytes (Key and Value, layers, KV heads, head size, bytes per number).
4. KV per request: $131{,}072 \times 8{,}000 = 1.05$ GB.
5. $60.9 / 1.05 = 58$ active requests.

The same steps scripted for three GPU sizes give:

| Tokens per request | 24 GB GPU | 48 GB GPU | 80 GB GPU |
|---|---|---|---|
| 2,000 | 18 | 110 | 232 |
| 8,000 | 4 | 27 | 58 |
| 32,000 | 1 | 6 | 14 |

- **Tokens matter a lot:** 2,000 to 8,000 tokens cuts requests to about a quarter.
- **Bigger GPUs help more than their size:** 80 GB is 3.3 times 24 GB but serves about 13 times the 2,000-token requests, because weights take the same 16 GB on both.

### Limit 2: Speed per user
All active requests share the GPU's total token rate: adding requests raises the total but slows each one.

$$
\text{Active requests} = \frac{\text{Total tokens per second}}{\text{Tokens per second per user}}
$$

People read 4 to 5 words (about 6 tokens) per second, so 15 to 20 tokens per second is comfortably faster. The total depends on GPU, model and prompt length, so measure it. Example: $2{,}000 / 20 = 100$. Memory allows 58, speed allows 100, so the real limit is **58**.

### Active requests to online users

$$
\text{Active requests} = \text{Online users} \times \frac{\text{Time to generate}}{\text{Time between two messages}}
$$

With one message per 60 s and 10 s per answer: 1,000 online users give $1{,}000 \times 10 / 60 = 167$ active requests. Reversed, $58 \times 60 / 10 = 348$ online users. Traffic is uneven, so plan for about 70% of the limit: about **240** online users.

### Measuring the real number

```bash
vllm serve meta-llama/Llama-3.1-8B-Instruct --max-model-len 8000

vllm bench serve \
  --model meta-llama/Llama-3.1-8B-Instruct \
  --dataset-name random \
  --random-input-len 1500 \
  --random-output-len 300 \
  --num-prompts 500 \
  --max-concurrency 50
```

- `--max-model-len`: maximum tokens per request (prompt plus answer).
- Startup log, e.g. `Maximum concurrency for 8,000 tokens per request: 58.00x`: vLLM's own **memory** limit, assuming every request uses the maximum; it says nothing about speed, and depends on the memory actually free.
- `--max-num-seqs`: maximum requests per step. If lower than the memory limit, it becomes the limit.
- Set input and output lengths to match your app, and run concurrency 10, 25, 50, 100, 200.
- Record **TTFT** (wait for the first token) and **TPOT** (time per later token; 50 ms = 20 tokens per second). The last level where both are acceptable is your limit.

## Diagram(s)

### Finding the limit
```mermaid
flowchart TD
    M["Memory limit"] --> S{"Take the smallest"}
    T["Speed limit"] --> S
    N["max-num-seqs"] --> S
    S --> B["Confirm with vllm bench serve"]
    B --> O["Convert to online users"]
```

## Trade-offs & Pitfalls

### Crossing the limit
vLLM does not crash. New requests **queue** (TTFT rises), and some running ones are **preempted**: stopped and recomputed later, with a log warning. Many warnings mean the cache is too small: reduce `--max-num-seqs` or tokens per request, or add a GPU.

### Serving more users

| Lever | Effect |
|---|---|
| Fewer tokens per request (shorter prompts, only recent chat history, capped answers) | Half the tokens, double the requests |
| Quantize | 24 GB GPU: weights 16.1 GB to about 4.5 GB at 4-bit; 8,000-token requests from 4 to 15 |
| Prefix caching | A shared system prompt is stored once; on by default for most text models |
| Smaller model | Usually smaller weights and KV cache, and faster generation |
| Second GPU | Run a second server copy and split requests (after the levers above) |

Needed inputs: free KV cache memory, tokens per request and required speed. Calculate, then confirm by benchmarking.

## Key Takeaways
- Size for active requests, not online users.
- Real limit = the smallest of memory, speed and `--max-num-seqs`.
- Overload causes queueing and preemption, not a crash.
- Doubling GPU memory can more than double users, since weights are a fixed cost.
