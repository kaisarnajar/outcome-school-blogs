# AI Agent vs Agentic AI

> **Step 10: AI Agents and Agentic Systems** · ⏱️ 12 min read · [Read original](https://outcomeschool.com/blog/ai-agent-vs-agentic-ai)

## TL;DR
An AI Agent is a single LLM-based system that uses tools in a loop to finish one specific task. Agentic AI is a bigger system in which many specialized agents, coordinated by an orchestrator and sharing memory, decompose and pursue a complex goal with little human help. Start with one agent and move to Agentic AI only when one agent is not enough.

## Key Concepts
- **LLM limit** — reads and writes text only; cannot check weather, send email or book tickets by itself.
- **AI Agent** — system built around an LLM that uses tools to complete a specific task on its own.
- **Tool** — a piece of code doing one real action (web search, DB read, send email).
- **Agentic AI** — multiple agents that break a big goal into tasks, share memory and coordinate to reach it with minimal human help.
- **"Agentic"** — from "agency": ability to act and decide on one's own. Not one worker, but a team with a manager.
- **Task decomposition** — splitting a goal into smaller tasks.
- **Orchestrator** — agent (e.g. Planner) that splits the goal and assigns tasks.
- **Shared memory** — store all agents read and write.

## How It Works

### AI Agent
- Example: support agent gets "Where is my order 101?" -> understands -> decides it needs order details -> calls "get order status" (101) -> reads "Shipped, arriving tomorrow" -> replies. One task within a clear boundary (no marketing plans, no bug fixing).
- Works in a **loop**: task -> LLM thinks and picks tool and input -> our code runs the tool -> LLM reads result -> final answer (or back to LLM step if not done).
- **Key point:** the LLM does not run the tool; it only recommends the tool and input. Our code (the agent) runs it and returns the result.
- Simplified loop: send messages and tool list to the LLM; if final answer, return it; else run the tool and append both the recommendation and result to messages so the LLM remembers; repeat.
- Parts: LLM (understands and decides), tools (real actions), loop (until done), short-term memory (messages of the current task).

### Agentic AI
- Trigger: "Plan a 5-day trip to Japan for my family within 3,000 dollars" is many tasks: flights, hotels, daily plan, weather, budget, fix if a flight sells out.
- A single agent with many tools struggles: more mistakes with too many tools and steps, an early mistake breaks everything after it, nobody checks the work.
- Flow:
  1. Planner Agent decomposes the goal.
  2. Each task goes to a specialized agent (Flight, Hotel, Itinerary).
  3. Agents write results to shared memory (Hotel Agent reads flight dates before booking).
  4. Reviewer Agent checks the plan; total is 3,400 dollars, so it asks the Hotel Agent for a cheaper hotel.
  5. Plan fits budget -> final plan to user.
- The system fixed its own mistake with no human instruction.
- Parts: many specialized agents, orchestrator, shared and long-term memory, self-checking, high autonomy (long runs, little human input).

### Same problem both ways (refunds)
| | AI Agent | Agentic AI |
|---|---|---|
| Setup | One agent checks order and refund rules, issues refund for order 101 | Goal "handle all refunds this week": Planner groups requests, Fraud Agent checks suspicious ones, Refund Agent issues, Accounting Agent updates records, Reviewer checks totals |
| Pro | Simple, fast, cheap, easy to test | Handles long complex workflow end to end with little human help |
| Con | Only that one task; cannot handle fraud check plus accounting flow well | Harder to build, costlier (many LLM calls), slower, harder to debug |

### Comparison
| Point | AI Agent | Agentic AI |
|---|---|---|
| What it is | One system, one task | Many agents, one goal |
| Scope | Narrow, specific | Broad, complex |
| Planning | Simple, step by step | Breaks goal into many tasks |
| Agents | One | Many, specialized |
| Memory | Mostly short-term | Shared and long-term |
| Autonomy | Within clear boundary | High, long workflows |
| Self-correction | Limited | Agents review and fix others |
| Cost and speed | Cheaper, faster | Costlier, slower |
| Example | Order support agent | Full family trip planner |

An AI Agent is a building block: every Agentic AI system contains agents, but not every agent is Agentic AI.

## Diagram(s)

### Single agent loop
```mermaid
flowchart TD
    A["Task from the user"] --> B["LLM picks a tool and input"]
    B --> C["Our code runs the tool"]
    C --> D["LLM reads the result"]
    D -->|"not done"| B
    D -->|"done"| E["Final answer"]
```

### Agentic AI for the Japan trip
```mermaid
flowchart TD
    G["Goal: 5-day Japan trip, 3000 dollars"] --> P["Planner Agent"]
    P --> F["Flight Agent"]
    P --> H["Hotel Agent"]
    P --> I["Itinerary Agent"]
    F --> M["Shared Memory"]
    H --> M
    I --> M
    M --> R["Reviewer Agent<br/>checks budget"]
    R -->|"over budget"| H
    R -->|"fits"| O["Final trip plan"]
```

## Trade-offs & Pitfalls
- Agentic AI: higher cost (many LLM calls), slower, harder to debug.
- Single agent: cannot handle multi-team, multi-system flows well.
- Use AI Agent when the task is clear and bounded (order questions, summarizing an email), speed and cost matter, and easy testing is wanted.
- Use Agentic AI when the goal is big, needs many steps and skills, needs planning, checking and fixing, and higher cost and latency are acceptable.

## Key Takeaways
- An LLM alone cannot act; an agent adds tools and a loop.
- The LLM recommends tool calls; our code executes them.
- Agentic AI = orchestrator + specialized agents + shared memory + self-checking + high autonomy.
- Task decomposition and a reviewer agent let the system self-correct.
- Every Agentic AI system contains agents; not every agent is Agentic AI.
- Agentic AI trades cost, speed and debuggability for handling complex workflows.
- Start with one agent; move to Agentic AI only when one is not enough.
