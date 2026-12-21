# What is Agentic AI? Agentic AI vs Generative AI Explained

> **Step 10: AI Agents and Agentic Systems** · ⏱️ 13 min read · [Read original](https://outcomeschool.com/blog/agentic-ai-vs-generative-ai)

## TL;DR
Generative AI creates content (text, images, audio, code) in response to a prompt, gives one response, then stops. Agentic AI takes a goal, plans steps, uses tools, observes results, and loops until the goal is done. Agentic AI does not replace Generative AI: it wraps a generative LLM with tools, memory, and a loop.

## Key Concepts
- **Generative AI** — AI that creates new content from a prompt; one prompt, one response, then it waits. Text versions are based on LLMs (ChatGPT, Claude, Gemini). It can only write, not act (it can describe how to book a flight but cannot book one).
- **Agentic AI** — a system that takes a goal, breaks it into steps, uses tools, checks results, and works on its own until done ("agent" = someone who acts on our behalf, like a travel agent).
- **AI Agent** — the software doing this: an LLM thinks and decides, the surrounding code acts.
- **Parts** — LLM (thinks, plans, decides), tools (functions like `search_flights`, `book_ticket`, `send_email`, `read_file`), memory (goal, steps taken, results), loop (repeat until goal reached).
- **Multi-agent** — a big goal split across agents (one searches, another writes the report); still Agentic AI.
- The LLM never runs a tool: it only names the tool and the input; agent code runs it and returns the result (function calling).

## How It Works
### The agent loop (think, act, observe, check)
1. **Think** — LLM looks at the goal and everything so far and decides the next step.
2. **Act** — if a tool is needed, LLM recommends tool and input; agent code runs it.
3. **Observe** — tool result goes back to the LLM.
4. **Check** — LLM decides if the goal is done; if not, back to step 1.

```
goal = "Book the cheapest flight ..."
history = [goal]
for step in range(20):
    decision = llm.decide(history)        # think + check
    if decision.is_done:
        print(decision.final_answer); break
    result = run_tool(decision.tool_name, decision.tool_input)  # act
    history.append(result)                # observe (memory)
```
`range(20)` is a step limit so a stuck agent stops. `llm.decide` and `run_tool` are simplified names. This pattern is the ReAct agent.

### Example: book a flight
Goal: "Book the cheapest flight Delhi to Mumbai next Friday and add it to my calendar." Tools: `search_flights`, `book_ticket`, `add_to_calendar`.
1. Think, call `search_flights`. 2. Observe 5 flights, cheapest 4,200 rupees at 7 AM. 3. Think, call `book_ticket`. 4. Observe "Booking confirmed, AB123". 5. Think, call `add_to_calendar`. 6. Observe "Event added"; check: done; final reply.
One instruction, three tools, the agent chose every step. If the flight sells out, `book_ticket` returns an error, and the agent reads it and books the next cheapest flight. Reacting to results of its own actions is central to Agentic AI.

### Agentic vs Generative
Request: "Find top 3 complaints in this week's customer emails and send a summary to my manager." Generative: we paste emails, model writes summary, we send it (AI did one step). Agentic: agent reads emails via email tool, finds complaints, writes summary, sends it (we gave only the goal).
The line is blurry: a chat app with one or two tools (web search) is a small step toward agentic; fully agentic means planning many steps and working on its own.

| Feature | Generative AI | Agentic AI |
|---|---|---|
| Main job | Creates content | Completes goals |
| Input | A prompt | A goal |
| Output | One response | Actions and a final result |
| Steps | One, then stops | Many, in a loop |
| Tools | Usually none | Uses tools to act |
| Next step | Human asks each time | Agent decides |
| Reacts to | Our next message | Results of its own actions |
| Example | Writing an email | Writing and sending an email |
| Risk | Wrong answer | Wrong action (wrong booking) |

## Diagram(s)
### The agentic loop
```mermaid
flowchart TD
A["Goal given"] --> B["Think:<br/>plan next step"]
B --> C["Act:<br/>run a tool"]
C --> D["Observe:<br/>read the result"]
D --> E{"Is the goal complete?"}
E -->|"not done"| B
E -->|"done"| F["Final answer"]
```

### Generative vs agentic flow
```mermaid
flowchart LR
P["Prompt"] --> G["Generative AI"] --> R["One response, stops"]
Goal["Goal"] --> AG["Agent: LLM + tools + memory + loop"] --> Act["Actions and final result"]
```

## Trade-offs & Pitfalls
- Use **Generative AI** when we want something to read and will act on it ourselves: product descriptions, emails, poems, explanations, summarizing a pasted document, images.
- Use **Agentic AI** when the task needs many steps, tools, and decisions based on results: booking across sites, fixing a bug (read files, edit, run tests), multi-search research, end-to-end support tickets.
- Real actions mean costlier mistakes: for risky actions (payments, deleting data) require human approval.
- Agentic AI is slower and costs more (many LLM calls); if one response is enough, use Generative AI.
- Always cap loop steps.

## FAQ
- Is ChatGPT Generative or Agentic? Core is Generative (LLM); with a tool or two it moves slightly toward agentic; fully agentic only when it plans many steps and works on its own.
- Does the LLM run tools? No, agent code does.
- Why a step limit? So a stuck agent ends instead of running forever.
- More expensive? Yes, many LLM calls per goal.

## Key Takeaways
- Generative AI makes content; Agentic AI completes goals.
- Agent = LLM + tools + memory + loop.
- Loop: think, act, observe, check, repeat until done.
- The LLM only recommends tool calls; our code executes them.
- Agentic AI uses Generative AI inside; it does not replace it.
- Agents adapt to errors by reading tool results.
- Agentic cost: slower, pricier, riskier; add step limits and human approval for risky actions.
- Want something to read: Generative; want something done: Agentic.
