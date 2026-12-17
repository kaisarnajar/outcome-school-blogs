# LangChain vs LangGraph vs LangSmith

> **Step 11: Agentic Engineering and Agent Frameworks** · ⏱️ 14 min read · [Read original](https://outcomeschool.com/blog/langchain-vs-langgraph-vs-langsmith)

## TL;DR
Three tools from the same company solving three problems. LangChain gives ready-made building blocks to connect models, prompts, tools and retrievers. LangGraph controls the agent flow as a graph of nodes, edges and shared state. LangSmith is a platform to trace, evaluate and monitor what the application does. They are complementary, not replacements.

## Key Concepts
- **Problem 1: connecting parts** (LLM, prompts, documents, tools) -> LangChain.
- **Problem 2: controlling flow** (next step, repeat, stop, ask a human) -> LangGraph.
- **Problem 3: seeing what happened** (inputs, replies, latency, cost) -> LangSmith.
- **LangChain** — open-source framework of building blocks linked like a chain; output of one block is input of the next.
- **LangGraph** — open-source framework from the LangChain team to build agents as a graph.
- **LangSmith** — platform to trace, debug, test, evaluate and monitor LLM apps.
- **Trace** — complete step-by-step record of one request.

## How It Works

### Building from scratch hurts
For a support assistant (read question, search docs, maybe call an order tool, answer) we would hand-write: LLM calls (rewritten when switching provider), prompt filling, document search, tool calling, state across long tasks, and debugging of yesterday's wrong answer.

### LangChain
- Blocks: **models** (one interface for many providers; switch with one line), **prompt templates**, **document loaders and retrievers**, **tools**, **agents** (ready-made loop of LLM plus tools).
- Chain example: `prompt | model`; `|` sends the left output to the right. `invoke` fills the `{review}` blank, then calls the model. Summarizing "shoes comfortable, delivery took 10 days" gives "Comfortable shoes, but the delivery was slow."
- Works for straight-line flows (A, B, C). Real agents loop, branch, wait for humans and resume, which needs LangGraph.

### LangGraph
- **Node** = a step (function); **edge** = arrow to the next node; **conditional edge** = picks next node by condition; **state** = shared data every node reads and updates.
- Example: `write_reply` -> `review_reply` -> if approved END, else back to `write_reply` (a loop a plain chain cannot do).
- Code shape: define `State` (TypedDict: question, reply, approved); nodes return the part of state they update; `add_edge` for fixed order; `add_conditional_edges` with a `route` function (END if approved else `write_reply`); `compile()` gives an app; `invoke` runs it.
- Caveat: in real apps limit the number of loops so it does not rewrite forever.
- Features for long-running agents:
  - **Persistence** — a checkpointer saves state after every step; after a crash it resumes from the last step.
  - **Human-in-the-loop** — pause for approval (e.g. before a refund), then continue.
  - **Memory** — keep state across conversation messages.
- LangGraph does not replace LangChain: from LangChain 1.0, its ready-made agents are built on LangGraph.

### LangSmith
- Why: a customer complains about a wrong refund answer; we need the prompt sent, documents found, tool called and returned, slow step, and cost.
- Not a build library; it is a hosted platform and not tied to LangChain (works with LangChain, LangGraph or plain code).
- Trace shows each step, order and time, e.g. total 2.4s: write_reply 1.1s, review_reply 0.6s (not approved), write_reply 0.5s, review_reply 0.2s (approved). Open any step for exact input and output.
- Enable for LangChain/LangGraph with env vars only: `LANGSMITH_TRACING=true` and `LANGSMITH_API_KEY`; no code changes.
- For plain Python, add the `@traceable` decorator.
- Also: **evaluation** (dataset of test questions with expected answers, run before release), **monitoring** (cost, speed, errors on dashboards), **prompt management** (save, change, compare versions).

### Together
LangChain provides parts (model, prompts, tools, retrievers); LangGraph uses them inside nodes and decides the flow; LangSmith watches and records everything. Refund agent: LangChain connects the LLM and "check order" tool; LangGraph flows check order -> decide refund -> pause for human approval -> issue refund; LangSmith traces each request and tests on 100 sample cases before each release.

### Comparison
| Point | LangChain | LangGraph | LangSmith |
|---|---|---|---|
| What | Framework with building blocks | Framework to control agent flow | Platform to trace, test, monitor |
| Main job | Connect models, prompts, tools | Decide which step runs next | Show what happened inside |
| Flow shape | Mostly straight line | Graph with loops and branches | Not about flow |
| State | Passed block to block | Shared, saved after every step | Records state of each step |
| Control | Less, faster to start | Full control | Not about building |
| Open-source | Yes | Yes | No, hosted |
| Best for | Simple chains, standard agents | Complex long-running multi-step agents | Debugging, evaluation, monitoring |

## Diagram(s)

### How the three layer together
```mermaid
flowchart TD
    S["LangSmith<br/>sees, tests, monitors everything"]
    G["LangGraph<br/>nodes, edges, state, loops, human approval"]
    C["LangChain<br/>models, prompts, tools, retrievers"]
    S -->|"observes"| G
    G -->|"uses"| C
```

### Reply-and-review graph
```mermaid
flowchart TD
    A["START"] --> B["write_reply"]
    B --> C["review_reply"]
    C --> D{"Is the reply good?"}
    D -->|"yes"| E["END"]
    D -->|"no"| B
```

## Trade-offs & Pitfalls
- LangChain: quick to start but less control and mostly linear.
- LangGraph: full control but you design every step; cap loops.
- LangSmith: hosted and not open-source.
- Use LangChain for fast builds, simple flows, standard agents; LangGraph for loops, branches, many steps, human approval, crash recovery, full control; LangSmith for step visibility, pre-release quality tests, production monitoring (works with either or neither).

## Key Takeaways
- Three problems, three tools: connect (LangChain), control (LangGraph), observe (LangSmith).
- `prompt | model` chains blocks; switching provider is a one-line change.
- LangGraph = nodes + edges + conditional edges + shared state, enabling loops.
- Checkpointer persistence gives crash recovery; human-in-the-loop pauses for approval.
- LangGraph does not replace LangChain; LangChain 1.0 agents run on LangGraph.
- LangSmith traces via env vars (no code change) or `@traceable`, and is not tied to LangChain.
- LangSmith also covers evaluation, monitoring and prompt management.
