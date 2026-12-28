# Self-Hosted LLM vs API: When Does Self-Hosting Become Cheaper?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 13 min read · [Read original](https://outcomeschool.com/blog/self-hosted-llm-vs-api)

## TL;DR
An API charges per token; a GPU charges per hour, even when idle. Self-hosting wins only with enough daily requests to keep the GPU busy, and the crossing point depends on the API price, GPU price and team time. After finding it, check that the GPU can serve the peak.

## Key Concepts
- **Token** — a small piece of text (word or part of a word); input and output are priced separately, output usually higher.
- **Break-even point** — request volume where both options cost the same.
- **Utilization** — how busy the GPU is; it sets the real cost per token.
- **Prompt caching / batch processing** — API discounts for repeated prompt parts / requests that can wait hours.

## How It Works

All prices are examples.

### API cost

$$
\text{Cost per request} = \text{Input tokens} \times \text{Input price} + \text{Output tokens} \times \text{Output price}
$$

With 2,000 input tokens at USD 2 per million and 500 output tokens at USD 10 per million: USD 0.004 + USD 0.005 = **USD 0.009**. No requests cost nothing; double the requests cost double.

### Self-hosting cost
An open model on a rented or bought GPU, served by an engine like vLLM. One request or 10,000 in an hour cost the same.

| Item (per month) | Calculation | Cost |
|---|---|---|
| GPU | 730 hours × USD 3 | USD 2,190 |
| People (setup, updates, monitoring, fixes) | 20 hours × USD 60 | USD 1,200 |
| **Total** | | **USD 3,390** |

Like a taxi (pay per ride) versus your own car (pay even when parked).

### Break-even

$$
\text{Break-even requests per month} = \frac{\text{Self-hosting cost per month}}{\text{API cost per request}}
$$

3,390 / 0.009 = 376,667 per month, or about **12,556 per day**.

| Requests per day | API per month | Self-host per month | Cheaper |
|---|---|---|---|
| 1,000 | USD 270 | USD 3,390 | API |
| 5,000 | USD 1,350 | USD 3,390 | API |
| 12,556 | USD 3,390 | USD 3,390 | Same |
| 20,000 | USD 5,400 | USD 3,390 | Self-hosting |
| 50,000 | USD 13,500 | USD 3,390 | Self-hosting |

Self-hosting stays flat only until one GPU is full; then add another.

### Calculator

```python
def api_cost_per_request(input_tokens, output_tokens, input_price, output_price):
    return (input_tokens * input_price + output_tokens * output_price) / 1_000_000

def self_hosted_per_month(gpu_price_per_hour, gpus=1, people_cost=1200):
    return gpu_price_per_hour * 730 * gpus + people_cost
```

Break-even per day = monthly cost / cost per request / 30.

### The API price changes everything

| API | Price per million (input / output) | Per request | Break-even per day |
|---|---|---|---|
| Large model | USD 2 / USD 10 | USD 0.0090 | 12,556 |
| Small model | USD 0.10 / USD 0.40 | USD 0.0004 | 282,500 |

Compare the **same kind of model** on both sides. Open models are also sold as cheap APIs, because providers keep GPUs busy with many customers. Ask:

1. Can an open model do the task as well as the large one? If so, switching saves a lot, even through an API.
2. Is running it yourself cheaper still? That needs much more traffic.

So much of the saving comes from the **open model**, not self-hosting. Use the price you really pay: caching and batch discounts push break-even further away.

### The idle GPU
At 2,000 tokens per second and USD 3 per hour: 7.2 million tokens per hour when fully busy, so USD 3 / 7.2 = USD 0.42 per million.

| Busy | Tokens per hour | Cost per 1M output tokens |
|---|---|---|
| 100% | 7.2M | USD 0.42 |
| 50% | 3.6M | USD 0.83 |
| 25% | 1.8M | USD 1.67 |
| 10% | 0.72M | USD 4.17 |

Traffic is usually high by day and low at night, so assume something realistic like **25%**. Two helps:

- Move work that can wait (e.g. document summaries) to the night.
- Turn the GPU off when unused (if billed by the minute), but the next user waits for the model to load again.

### Can the GPU handle the traffic?
500 output tokens per request, busiest hour 4× the average, GPU does 2,000 tokens per second.

| Requests per day | Average tokens/s | Peak tokens/s | GPUs |
|---|---|---|---|
| 12,556 | about 73 | about 290 | 1, easily |
| 282,500 | about 1,635 | about 6,540 | 4 |

With a 4× peak, the GPUs are at most 25% busy over the day, so 500 output tokens cost at least **USD 0.0008**.

- Versus the small API (USD 0.0004): self-hosting costs at least double, and more traffic does not help because GPUs grow with it.
- Versus the large API (USD 0.009): about 11 times our GPU cost, so self-hosting wins past break-even.

### Reasons other than cost
- **Privacy:** law or contract keeps data on your servers.
- **Own model:** your fine-tune has no well-priced API.
- **Control:** the model changes only when you change it.
- **Quality:** the best models are often API-only, which rules out self-hosting.

### Comparison

| Aspect | API | Self-hosted |
|---|---|---|
| Pay for | Tokens | GPU hours and people |
| No traffic | Zero | Full cost |
| More traffic | Grows per request | Flat until another GPU |
| Team work | Very little | Setup, updates, monitoring |
| Models | Open and closed | Only open |
| Data goes to | API company | Stays with us |

## Diagram(s)

### Choosing an option
```mermaid
flowchart TD
    A{"Must data stay on our servers?"} -->|"yes"| S["Self-host"]
    A -->|"no"| B{"Does an open model do the task?"}
    B -->|"no"| API["Use an API for the best models"]
    B -->|"yes"| C{"High, steady traffic keeps GPU busy?"}
    C -->|"no"| O["Open model through an API"]
    C -->|"yes"| S
```

## Trade-offs & Pitfalls
- **API:** starting out, low or unstable traffic, or need the best models.
- **Open model via API:** it does the task, but traffic cannot keep a GPU busy.
- **Self-host:** high steady traffic, GPU busy most of the day, or data cannot leave.
- Do not forget people cost, idle time or the peak.
- **Practical path:** start with an API, log input and output tokens per request, after a month run the calculator. Well above break-even (like 2×) makes self-hosting worth trying; slightly above is not worth the work.

## Key Takeaways
- API cost scales with tokens; GPU cost with time.
- Break-even = monthly self-hosting cost / API cost per request.
- USD 3,390 against USD 0.009 per request gives about 12,556 requests per day.
- The same GPU costs USD 0.42 to USD 4.17 per million tokens depending on utilization.
- A cheap API may never be beaten, even at high traffic.
- Always check peak capacity after break-even.
