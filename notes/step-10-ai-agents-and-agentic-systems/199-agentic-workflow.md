# What is an Agentic Workflow? AI Agent vs Workflow Explained

> **Step 10: AI Agents and Agentic Systems** · ⏱️ 11 min read · [Read original](https://outcomeschool.com/blog/agentic-workflow)

## TL;DR
An Agentic Workflow is a system where an LLM, with tools, does a task in many steps (plan, act, check, improve) instead of one answer. In a workflow our code fixes the steps in advance; in an AI Agent the LLM decides the next step while running. Both are agentic; the difference is who controls the steps.

## Key Concepts
- **Single LLM call** — prompt in, answer out; cannot look up docs, check itself, or recover if one part is wrong.
- **Agentic Workflow** — one or more LLM calls plus tools working through a task in multiple steps.
- **Tool** — a function our code runs (web search, read file, query DB). The LLM never runs it; it recommends a tool and input, our code runs it and returns the result.
- **Workflow** — LLMs and tools in fixed steps written in our code.
- **AI Agent** — LLM-centred system that decides its own next step in a loop, uses tools, reads results, continues until done.

## How It Works
### Workflow
Path decided before the task starts; the LLM works inside each step but does not choose steps. Blog example: LLM drafts, code fetches product docs, LLM fixes facts against docs, LLM translates to Hindi.

```python
def blog_workflow(topic):
    draft = llm(f"Write a blog post on: {topic}")
    docs = fetch_product_docs(topic)
    checked = llm(f"Fix any facts ... Draft: {draft} Docs: {docs}")
    return llm(f"Translate this into Hindi: {checked}")
```

- Pros: predictable, easy to test and debug (know which step failed), cheaper and faster.
- Con: cannot handle tasks needing unplanned steps.

### Common workflow patterns
- **Prompt chaining** — output of one call is input of the next; optional code checks between steps (e.g. draft longer than 500 words?).
- **Routing** — first call classifies input, code sends it to the right step (support message -> billing, technical, refund, each with its own prompt).
- **Parallelization** — many calls at once on parts of the task, code combines results (grammar, facts, tone checks on one draft).
- **Orchestrator-workers** — orchestrator LLM splits task into sub-tasks, worker LLM calls do them. Sub-tasks not fixed in advance, so closer to an agent.
- **Evaluator-optimizer** — writer call answers, reviewer call gives feedback, writer improves; repeat until review passes or a round limit is reached.

### AI Agent
Loop: task -> LLM recommends next tool and input -> our code runs it -> LLM reads result -> done? If not, repeat; if yes, return final answer. No fixed path.

Example "Find why the login test is failing and fix it":
1. Run tests: test_login fails with "token expired".
2. Read auth.py: token expiry is 0 seconds.
3. Edit to 3600 seconds.
4. Rerun tests: all pass; return answer.

Nobody wrote these steps; each was chosen after seeing the previous result.

```python
def run_agent(task, tools, max_steps=10):
    messages = [{"role": "user", "content": task}]
    for _ in range(max_steps):
        reply = llm_with_tools(messages, tools)
        if reply.tool_call is None:
            return reply.text
        result = tools[reply.tool_call.name](**reply.tool_call.input)
        messages.append({"role": "assistant", "content": reply.text})
        messages.append({"role": "tool", "content": result})
    return "Stopped: too many steps"
```

- No tool call means done; a tool call means our code runs it and appends the result. `max_steps` prevents endless looping and overspending. Simplified: real APIs need specific message formats.
- Pros: handles open-ended tasks; recovers from errors since it sees each result.
- Cons: less predictable (runs differ), costlier and slower (many calls), harder to test, mistakes accumulate.

### AI Agent vs Workflow
| Point | Workflow | AI Agent |
|---|---|---|
| Who decides steps | Our code, in advance | The LLM, while running |
| Path | Fixed, same every run | Changes based on results |
| Best for | Known steps | Open-ended, unknown steps |
| Predictability | High | Lower |
| Cost and speed | Lower cost, faster | Higher cost, slower |
| Testing | Easy | Harder |
| Example | Draft, check facts, translate | Find and fix a failing test |

### When to use which
Start with the simplest thing that works.
- Single call enough: use a single call.
- Steps known in advance: workflow (invoice processing, ticket sorting, write and translate content).
- Steps unknowable, needs exploration: AI Agent (coding and research agents).
- Mix is common: routing sorts support messages, only hard technical issues go to an agent that inspects logs and code.

## Diagram(s)
### Agent loop
```mermaid
flowchart TD
    A["Task"] --> B["LLM recommends next tool and input"]
    B --> C["Our code runs the tool"]
    C --> D["LLM reads the result"]
    D --> E{"Done?"}
    E -->|"no"| B
    E -->|"yes"| F["Return final answer"]
```

### Evaluator-optimizer pattern
```mermaid
flowchart TD
    A["Writer LLM produces answer"] --> B["Reviewer LLM"]
    B -->|"feedback"| A
    B -->|"good or round limit"| C["Final answer"]
```

## Trade-offs & Pitfalls
- Workflows are rigid; agents are unpredictable, costly, and hard to debug.
- Agent errors compound over many steps; give a step limit and only the tools it needs.

## FAQ
- **Does the LLM run tools itself?** — No, for both workflows and agents; it recommends, our code runs.
- **Can workflow and agent be combined?** — Yes, e.g. routing plus an agent for hard issues.
- **Why a step limit?** — To stop endless loops and overspending, and to limit compounding mistakes.
- **Is orchestrator-workers a workflow or agent?** — A workflow pattern, but closest to an agent because sub-tasks are not fixed.

## Key Takeaways
- Agentic workflow = multi-step LLM plus tools instead of one call.
- Workflow: code controls steps; agent: LLM controls steps.
- The LLM only recommends tools; our code executes them.
- Five patterns: prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer.
- Workflows are predictable and cheap; agents are flexible but costlier and harder to test.
- Always start simple: single call, then workflow, then agent; real systems often mix them.
