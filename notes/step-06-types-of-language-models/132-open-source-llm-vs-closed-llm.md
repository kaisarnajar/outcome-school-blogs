# Open-Source LLM vs Closed LLM

> **Step 6: Types of Language Models** · ⏱️ 11 min read · [Read original](https://outcomeschool.com/blog/open-source-llm-vs-closed-llm)

## TL;DR
An Open-Source LLM has public weights, so anyone can download it, run it on their own machine, and fine-tune it. A Closed LLM keeps its weights private and is reachable only through the company's app or API. The trade is privacy, control, and no per-token bill (open) versus top quality and zero setup (closed). Many companies use both.

## Key Concepts
- **Weights (parameters)** — the billions of numbers an LLM stores after learning from text; the weights are the model. Having them means having the model; otherwise the owner must run it for us.
- **Open-Source LLM** — weights are public; download, run, and change it. Examples: Llama (Meta), Qwen, DeepSeek.
- **Closed LLM** — weights are private; use only via the company's app or API. Examples: models behind ChatGPT, Claude, Gemini.
- **Fine-tuning** — training the model a little more on our own data for our task (e.g. a hospital on its medical notes).
- **Open-weight** — only the weights are public; the accurate name for most "open-source" LLMs.
- **License** — terms attached to each open model; may limit commercial use or user count.
- **Ollama** — tool that downloads and runs open models locally.

## How It Works

### Recipe analogy
Weights = a chef's secret recipe. Open model: the chef gives us the recipe and we cook in our kitchen. Closed model: the chef keeps it and we must eat at the restaurant.

### Open-Source LLM
- Download weights once; the model runs on our machine or servers; the question never leaves our machine.
- Example: `ollama pull llama3.1:8b` then `ollama run llama3.1:8b "..."` runs an 8B Llama on a good laptop.
- Biggest open models have hundreds of billions of parameters and need several powerful GPUs.
- Pros: data stays with us; full control (nobody can change or remove our downloaded model); can fine-tune; no per-token bill (we pay for hardware).
- Cons: big models need expensive GPUs; we handle setup, scaling, updates; best open models are often slightly behind the best closed ones on the hardest tasks.
- Note: an open model can be used through a cloud provider (pay per token), and we can still move to our own servers anytime since weights are public.

### Closed LLM
- We send text to the company's servers; they run the model and return the answer. One API call (create client, pick model by name, set `max_tokens`, send message); no model is downloaded. We pay for tokens sent and received.
- Pros: usually the strongest models; no setup or GPUs; company handles scaling, updates, safety.
- Cons: data leaves our system; bill grows with usage; company can change model, price, or rules anytime; we cannot change how it works inside.

### Open-weight vs truly open-source
Three things can be shared: weights, training code, training data. Most popular "open-source" LLMs publish only the weights (training data and often code stay private), so they are open-weight. Read the license: some allow free commercial use, some add conditions (e.g. cap on product users).

### Comparison
| Point | Open-Source LLM | Closed LLM |
|---|---|---|
| Weights | Public, downloadable | Private |
| Where it runs | Our machine or servers | Company's servers |
| How we use it | Run it ourselves | App or API |
| Data privacy | Stays with us | Goes to the company |
| Cost | Hardware, no per-token bill | Pay per token |
| Setup | We manage GPUs | None |
| Customization | Full, fine-tune | Limited to what company offers |
| Quality | Very good, often slightly behind top | Usually strongest |
| Control over changes | We decide when to update | Company can change anytime |

### When to use which
- **Open** when: data is private (medical, bank) and must not leave; offline or on-device needed; very large steady volume makes own GPUs cheaper than per-token; we want to fine-tune.
- **Closed** when: best quality on hard tasks (complex reasoning, coding); fast start without hardware; small or unpredictable usage, so per-token is cheaper than idle GPUs.
- Examples: a bank assistant (private data) -> open model on bank servers; a small startup coding helper (low volume, top quality) -> closed API.
- Hybrid: small open model on own servers for simple tasks (sorting support tickets), closed model for hard questions; privacy and low cost for most requests, top quality where needed (see LLM Routing).

## Diagram(s)

### Where the model runs
```mermaid
flowchart LR
    subgraph O["Open-Source LLM"]
        W["Weights downloaded once"] --> S["Our server runs the model"] --> A1["Our app"]
    end
    subgraph C["Closed LLM"]
        A2["Our app"] -->|"prompt over internet"| CS["Company servers run the model"]
        CS -->|"answer"| A2
    end
```

### Choosing one
```mermaid
flowchart TD
    Q{"Data must stay private,<br/>offline, huge steady volume,<br/>or need fine-tuning?"}
    Q -->|"yes"| OP["Open-Source LLM"]
    Q -->|"no"| Q2{"Need top quality,<br/>fast start, low or spiky usage?"}
    Q2 -->|"yes"| CL["Closed LLM"]
    Q2 -->|"mixed needs"| BO["Use both with routing"]
```

## Trade-offs & Pitfalls
- "Open-source" LLMs are usually only open-weight; check the license for commercial or user-count limits.
- Open is not free: GPU cost plus operations work.
- Closed gives convenience but means vendor dependence (price, model, rule changes) and data leaving our system.

## Key Takeaways
- Weights are the model; open vs closed is about who holds them.
- Open: privacy, control, fine-tuning, no per-token bill, but GPUs and ops are on us.
- Closed: strongest quality and no setup, but per-token cost, data sharing, and vendor control.
- Most "open-source" LLMs are open-weight: weights public, data and often code private.
- Open models can also be hosted by a cloud provider and moved to our own servers later.
- Closed models offer only limited customization; full fine-tuning needs the weights.
- Choose by privacy, volume, quality need, and offline needs; many teams mix both via routing.
