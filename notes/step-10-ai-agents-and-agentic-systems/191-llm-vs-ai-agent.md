# LLM vs AI Agent

> **Step 10: AI Agents and Agentic Systems** · ⏱️ 13 min read · [Read original](https://outcomeschool.com/blog/llm-vs-ai-agent)

## TL;DR
An LLM is a model: text in, text out, one response per call. An AI Agent is a system built around the same LLM, adding a goal, tools, memory, and a loop so it can act step by step until a goal is done. The LLM decides; the agent code does.

## Key Concepts
- **LLM** — model trained on huge text to predict the next token (a word or part of a word) over trillions of tokens; this teaches language, facts, and reasoning. One input gives one output.
- **AI Agent** — system around an LLM that uses tools, tracks what it did, and decides its next step until the goal is complete. Not a different model.
- **Analogy** — LLM is an expert on a phone call (knows a lot, touches nothing). Agent is the same expert at a desk with a computer, database, email, and notebook.
- **Workflow** — steps fixed in our code, LLM called at each step.

## How It Works
### What an LLM cannot do alone
- Take actions (send email, open site, run a query); it only writes text.
- Get new information (only training data plus the prompt; no today's weather or our database).
- Remember past calls (each call is separate; earlier messages must be resent).
- Check its work in the real world (cannot run the code it wrote).
Example: "Find the 3 biggest orders last week and email a summary to sales" - at best it writes SQL and a draft; we run and send.

### What turns an LLM into an agent
- **Goal** — task given.
- **Tools** — functions with a name, description, and inputs (`run_sql`, `send_email`, `search_web`).
- **Memory** — goal, steps, results; sent to the LLM every round.
- **Loop** — ask LLM "what next?", run the tool, add result to memory, until done.
The LLM only writes text; for a tool it emits a structured message (e.g. `{"tool": "run_sql", "input": "SELECT id, amount FROM orders WHERE ... ORDER BY amount DESC LIMIT 3"}`). Agent code reads it, runs the real function, returns the result. Split: LLM decides what, agent code does it.

### Example run
Tools: `run_sql`, `send_email`.
1. Agent sends goal + tool list; LLM recommends `run_sql`.
2. Code runs query: #1021 90,000 rupees, #1007 72,000, #1015 65,000; added to memory.
3. LLM sees data, writes summary, recommends `send_email`.
4. Code sends; "Email sent" goes to memory.
5. LLM sees all done; final message.
One instruction, 3 LLM calls, 2 tool runs. If the query errors, the error goes to the LLM, which fixes the query and retries; an LLM alone cannot do this.

```
memory = [goal]
for step in range(10):
    decision = llm.decide(memory, tools)
    if decision.is_done:
        print(decision.final_answer); break
    result = run_tool(decision.tool_name, decision.tool_input)
    memory.append(result)
```
`range(10)` stops a stuck agent. Names are simplified. Same LLM as the single `llm.generate` call; loop, tools, memory make it an agent.

### Comparison
| Feature | LLM | AI Agent |
|---|---|---|
| What it is | AI model | System around an LLM |
| Input | Prompt | Goal |
| Output | Text | Actions and final result |
| Tools | None alone | Uses tools to read and act |
| Memory | Only the prompt | Record of all steps and results |
| Steps | One per call | Many in a loop |
| Who decides next | Human | Agent via LLM |
| LLM calls | One | Many |
| Speed/cost | Faster, cheaper | Slower, costlier |
| Mistake risk | Wrong text | Wrong action (wrong email sent) |

## Diagram(s)
### Agent loop around an LLM
```mermaid
flowchart TD
A["Goal + tools"] --> B["LLM reads memory<br/>and decides next step"]
B -->|"needs a tool"| C["Agent code runs the tool"]
C --> D["Result added to memory"]
D --> B
B -->|"goal done"| E["Final answer"]
```

### Choosing LLM, workflow, or agent
```mermaid
flowchart TD
Q{"One step, text only?"} -->|"yes"| L["Use LLM directly"]
Q -->|"no"| W{"Are the steps always the same?"}
W -->|"yes"| WF["Workflow: our code + LLM per step"]
W -->|"no"| AG["AI Agent"]
```

## Trade-offs & Pitfalls
- **LLM directly** for one-step text tasks: summarizing, replying to email, translating, classifying tickets.
- **Agent** when many steps, tools needed, and next step depends on previous result: bug fixing (read, edit, run tests), multi-search research, support tickets (check order, refund, reply).
- **Workflow** when steps are always the same (daily: fetch sales, LLM summarizes, email). Easier to test and cheaper than an agent; use an agent only when steps cannot be decided in advance.
- Agents take real actions: give only needed tools and require human approval for risky actions (sending money, deleting data).

## FAQ
- Different model? No, same LLM plus goal, tools, memory, loop.
- LLM runs tools? No, it writes a structured message; agent code runs it.
- Slower and costlier? Yes (e.g. 3 LLM calls and 2 tool runs for one instruction).
- Workflow = agent? No: workflow steps are fixed in code, agent's LLM chooses.
- Prevent wrong actions? Minimal tools plus human approval.

## Key Takeaways
- LLM is a model; an agent is a system using it.
- Agent = LLM + goal + tools + memory + loop.
- LLM decides, code acts.
- LLMs alone cannot act, fetch new data, remember, or verify.
- Agents react to tool results and errors.
- Agents cost more (many calls) and risk wrong actions.
- Fixed steps: use a workflow.
- Bound loops and limit tools.
