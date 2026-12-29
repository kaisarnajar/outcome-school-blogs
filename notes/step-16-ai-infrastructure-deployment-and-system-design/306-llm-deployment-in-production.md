# How to Deploy an LLM in Production?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 13 min read · [Read original](https://outcomeschool.com/blog/llm-deployment-in-production)

## TL;DR
Pick a model, run it on GPUs with an inference server like vLLM, put an API layer in front, then add scaling, monitoring, and safe rollouts. Production must serve many users at once, fast and reliably, which a laptop setup cannot.

## Key Concepts
- **Inference server** — software that loads the model and answers requests (e.g. vLLM).
- **KV Cache** — saved work for earlier tokens so it is not repeated per new token; grows with users and conversation length.
- **Continuous batching** — GPU serves many requests together; a finished request is replaced immediately.
- **PagedAttention** — KV Cache stored in small fixed-size blocks (like notebook pages), not one big reserved block per request.
- **Quantization / tensor parallelism** — fewer bits per parameter / split the model across 2, 4, or 8 GPUs.
- **TTFT** — time to first token.
- **Canary release** — gradual traffic shift to a new version.
- **Evaluation set** — fixed test questions with known good answers.

## How It Works

### Laptop vs production
Production questions: where does it run and how much GPU memory? How to serve 1,000 users at once? What if traffic doubles at 9 AM and drops at night? How to catch slow or wrong answers? How to update safely?

### Step 1: Choose how to get the model
| Point | Hosted API | Self-hosted |
|---|---|---|
| Setup | Minutes | Days to weeks |
| Cost | Pay per token | Pay for GPUs (busy or not) |
| Privacy | Data goes to provider | Stays with us |
| Control | Limited | Full, can fine-tune |
| Best for | Fast start, low or spiky usage | Private data, high steady usage |

With a hosted API the provider does most steps; we focus on Steps 4, 6, 7. The rest assumes self-hosting an open model (Llama, Qwen).

### Step 2: Calculate GPU memory
The whole model must fit in GPU memory. Memory goes to weights and KV Cache.

$$
\text{Weights memory} = \text{parameters} \times \text{bytes per parameter}
$$

- Llama 3.1 8B at 16-bit (2 bytes): 8 billion x 2 = 16 GB.
- KV Cache about 128 KB per token: an 8,000-token conversation is about 1 GB; 20 concurrent = about 20 GB.
- Total = 16 + 20 = 36 GB, so a 48 GB or 80 GB GPU fits.
- Too big? Quantization: 4-bit = 0.5 byte/param, so 8B needs about 4 GB (quality may drop a little; test on our task). Or tensor parallelism: a 70B model needs about 140 GB for weights alone, so it is served across GPUs.

### Step 3: Run an inference server
Do not write a one-request-at-a-time loop: at 5 s per answer, user 1,000 waits over an hour. vLLM uses continuous batching (keeps GPU busy) and PagedAttention (little wasted memory, more users per GPU).
```
vllm serve meta-llama/Llama-3.1-8B-Instruct \
    --max-model-len 8192 \
    --gpu-memory-utilization 0.90 \
    --port 8000
```
- `--max-model-len 8192`: max input plus output tokens per request (matches the memory calculation).
- `--gpu-memory-utilization 0.90`: 90% of GPU memory for weights and KV Cache.
- vLLM is OpenAI-compatible: use the OpenAI client with `base_url="http://localhost:8000/v1"`; `stream=True` sends tokens as ready, so the app feels faster.

### Step 4: API layer in front
Never expose the inference server directly. The layer (API Gateway or custom service) provides: authentication; rate limiting (one user cannot block others); input checks (prompt injection); output checks (e.g. strip phone numbers); timeouts and retries (clear error instead of endless wait). See LLM guardrails.

### Step 5: Scale with traffic
Add copies of the inference server behind a load balancer. CPU usage is a poor signal since work is on the GPU; use queue length and TTFT. Example: each copy serves 50 users; queue keeps growing -> add a copy; at night remove copies. New copies are slow to start (many GB of weights to download and load), so keep spare copies ready and store weights close to servers.

### Step 6: Monitor
Track TTFT, tokens per second, error rate, GPU memory and usage, cost per request. Also check quality: sample real questions and answers and review by hand or with an LLM as judge.

### Step 7: Roll out safely
Canary release: run new next to old, send 5% of traffic, compare speed, errors, quality; then 25%, 50%, 100%; if worse, send all traffic back. Before canary, run an evaluation set; a score drop blocks the release. See Shadow Deployment for testing on real traffic without showing answers.

## Diagram(s)

### Production architecture
```mermaid
flowchart TD
    U["Users"] --> A["API Layer<br/>auth, rate limit, safety checks"]
    A --> LB["Load Balancer"]
    LB --> V1["vLLM copy 1<br/>GPU 1"]
    LB --> V2["vLLM copy 2<br/>GPU 2"]
    LB --> V3["vLLM copy N<br/>GPU N"]
    M["Monitoring"] -.-> A
    M -.-> LB
    M -.-> V1
```

### Safe rollout
```mermaid
flowchart LR
    E["Evaluation set"] --> C5["Canary 5%"] --> C25["25%"] --> C50["50%"] --> C100["100%"]
    C5 -.->|"worse"| RB["Rollback to old version"]
```

## Trade-offs & Pitfalls
- Self-hosting pays for GPUs even when idle; hosted API bills grow with usage and data leaves our system.
- Quantization may reduce quality; always test.
- Scaling on CPU usage misleads; slow cold starts need spare capacity.
- Every model, prompt, or setting change can silently worsen answers, so evaluate and canary.

## Key Takeaways
- Start by choosing hosted API vs self-hosting (privacy, volume, control).
- Weights memory = parameters x bytes per parameter; add KV Cache for concurrent users.
- Reduce memory with quantization or tensor parallelism.
- Use an inference server (vLLM): continuous batching and PagedAttention.
- Never expose the inference server directly; add auth, rate limits, guardrails, timeouts.
- Scale on queue length and TTFT, not CPU; plan for slow startup.
- Monitor speed, errors, cost, and answer quality.
- Ship changes via evaluation set, then canary release.
