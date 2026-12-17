# Prompt Engineering vs Context Engineering

> **Step 8: Prompt Engineering and Context Engineering** · ⏱️ 12 min read · [Read original](https://outcomeschool.com/blog/prompt-engineering-vs-context-engineering)

## TL;DR
Prompt Engineering is writing a clear instruction so an LLM gives the wanted answer ("how we ask"). Context Engineering is deciding everything the LLM sees before answering: instructions, documents, history, tool results, memory ("what the LLM sees"). Prompt Engineering is one part of Context Engineering; agents and apps with own data need the latter.

## Key Concepts
- **Context** — the only text the LLM sees in a request. It remembers nothing between requests. It answers only from the context plus what it learned in training.
- **Context contents** — system instructions, user message, conversation history, documents, tool definitions and results, memory (facts from older chats).
- **Context window** — maximum text the LLM can see at once, measured in tokens.
- **Prompt Engineering** — writing and refining instructions so the output is right and in the right format.
- **Context Engineering** — designing a system that fills the context window with the right information, in the right format, at the right time.
- **RAG** — searching documents and adding only the relevant pieces to the context.

## How It Works
### Prompt Engineering example
Weak prompt: "Summarize this." plus a review gives unpredictable output. Better prompt adds:
- **Role** — "You are a customer support analyst."
- **Clear task** — one-line summary plus one-word sentiment (positive, negative, mixed).
- **Output format** — `Summary: <one line>` / `Sentiment: <one word>`, so code can read it.

Other techniques:
- **Few-shot examples** — 2-3 input/output examples; the LLM follows the pattern.
- **Step-by-step thinking** — helps in tasks like math.
- **Clear limits** — e.g. "If the answer is not in the review, say you do not know."

Works well for one request, one answer.

### Why a good prompt is not enough
Support agent for a shoe store, user asks "Can I return the shoes I bought last week?". No prompt can answer without the order details, the return policy, and a tool to check the order or start a return. The LLM guesses and can invent a policy. That is a context problem, not a prompt problem.

Agents make it worse, since every step adds tool results and messages. After 50 steps:
- Window fills up and important information may be dropped.
- Answers get worse when key information is mixed with unrelated text.
- Every extra token costs money and slows the answer.

The question becomes "what does the LLM see at every step?"

### Context Engineering for the return question
The system builds the context from: system instructions (written with Prompt Engineering), memory (user prefers short answers), order details from the database (bought 7 days ago, delivered 3 days ago), return policy via RAG (only that piece, not all 200 help pages; returns within 30 days of delivery if unused), only the needed tools (`check_order`, `start_return`), then the user question. The LLM can now answer: yes, within 30 days if unused; shall I start the return?

Simplified code: `build_context` appends system instructions, `memory.get_preferences`, `orders.get_recent`, `help_docs.search(question, top_k=2)`, `conversation.get_summary` (summary, not every old message), then the question. Writing the instructions is one line; the rest decides what the LLM sees.

### Techniques of Context Engineering
- **Select** — add only what the current step needs (top 2 document pieces, only needed tools out of 100).
- **Compress** — shorten: summarize old messages after ~30, drop stale long tool results.
- **Write** — save outside the context to bring back later: plan or notes in a file, user facts in long-term memory.
- **Isolate** — split a big task across specialized agents, each with its own clean context (a research agent reads 20 pages, returns a short summary to the main agent).
- **Order and format** — clear structure and labels ("Order details", "Return policy").

Goal: the smallest set of information that is enough to do the task well.

### Comparison
| Point | Prompt Engineering | Context Engineering |
|---|---|---|
| Main question | How do we ask? | What does the LLM see? |
| Focus | Wording of the instruction | All information in the window |
| Scope | One part of the context | Whole context, including the prompt |
| Works on | Mostly fixed text written once | Information that changes per request or step |
| Techniques | Role, clear task, examples, format | Select, compress, write, isolate, order |
| Skills | Clear writing | System design: search, memory, tools, data pipelines |
| Best for | Single requests (summarizing) | Agents, long chats, apps with own data |
| Common failure | Unclear instruction | Missing, wrong, or too much information |

## Diagram(s)
### What goes into the context
```mermaid
flowchart TD
A["System instructions<br/>(Prompt Engineering)"] --> G["Context window"]
B["Memory"] --> G
C["Order details from database"] --> G
D["Return policy via RAG"] --> G
E["Needed tools only"] --> G
F["User question"] --> G
G --> H["LLM answer"]
```

### Context Engineering techniques
```mermaid
flowchart LR
S["Select"] --> G["Smallest sufficient context"]
C["Compress"] --> G
W["Write"] --> G
I["Isolate"] --> G
O["Order and format"] --> G
```

## Trade-offs & Pitfalls
- **Focus on Prompt Engineering** when the task is a single request (summarize, translate, email), all information is already in the user message, or output format/tone is off.
- **Focus on Context Engineering** when the LLM lacks information (company data, user history), when building multi-step tool-using agents, when long chats lose or mix up details, or when cost and speed worsen from a big context.
- Real applications use both.
- More context is not always better: unrelated text hurts answers, costs money, and adds latency.

## Key Takeaways
- Prompt Engineering is "how we ask"; Context Engineering is "what the LLM sees".
- The LLM has no memory between requests; the context is everything it gets.
- Prompt Engineering is a part of Context Engineering, not replaced by it.
- A perfect prompt cannot fix missing information; the LLM will guess or invent.
- Agents bloat context over many steps, hurting quality, cost, and speed.
- Core techniques: select, compress, write, isolate, order and format.
- RAG is the select technique: add only relevant documents.
- Aim for the smallest set of information that is enough for the task.
