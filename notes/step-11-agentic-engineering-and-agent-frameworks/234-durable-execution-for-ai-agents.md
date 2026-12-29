# What is Durable Execution for AI Agents?

> **Step 11: Agentic Engineering and Agent Frameworks** · ⏱️ 15 min read · [Read original](https://outcomeschool.com/blog/durable-execution-for-ai-agents)

## TL;DR
Durable execution saves the result of every completed step, so an agent that crashes continues from the last saved step instead of starting again, even on another machine. It works by replaying the workflow code and reading finished steps from a journal. This lets agents run for hours or days without losing work or repeating actions such as payments.

## Key Concepts
- **Workflow** — the code that decides the order of steps. It never touches the outside world directly.
- **Step** (activity, task) — work that touches the outside world: an LLM call, tool call or payment.
- **Journal** (event history) — the ordered, permanent record of every completed step.
- **Replay** — rerunning the workflow from the top, taking completed results from the journal.
- **Deterministic** — always takes the same path for the same input.
- **Idempotent** — running twice has the same effect as running once.

Analogy: a video game with a save point after every step.

## How It Works

### The problem
A travel agent searches a flight, books it, books a hotel and sends an email. If the server restarts right after the flight is booked, progress held in memory is gone. Starting again books a **second flight** and pays for the LLM calls again; stopping leaves the customer with no hotel and no email. The longer an agent runs, the more likely a timeout, service failure or release restart becomes.

### Replay after a crash
1. A new process loads the journal of that run.
2. It runs the workflow code from the top.
3. A step already in the journal is not run; its saved result is returned.
4. The first step not in the journal runs normally, and work continues from there.

### A small version in Python

```python
def step(name, fn):
    if name in journal:
        return journal[name]
    result = fn()
    journal[name] = result
    with open(FILE, "w") as f:
        json.dump(journal, f)
    return result
```

If the trip agent crashes after `book_flight`, the second run reads `search_flight` and `book_flight` from the journal and runs only `send_email`. A real engine also keeps a separate journal per run in a database, notices the dead process and restarts the run on another machine.

### Workflow code must be deterministic
Suppose the workflow calls the customer before 18:00 and emails otherwise. It calls at 17:59 and crashes; the replay at 18:01 takes the other branch, also emails, and no longer matches the journal.

- **Fix:** read the time inside a step, so the replay gets the saved value. The same goes for random numbers.
- **LLM calls must always be steps:** the answer is unpredictable once, then it is a saved value.
- **Agent loops:** put the turn number in the step name (`llm-0`, `tool-0`, `llm-1`...). After a crash in turn 7, earlier turns are refilled from the journal and not paid for again.

### Retries
The engine retries a failed step with growing waits (1 s, 2 s, 4 s) and leaves completed steps alone. Retry temporary errors (service down, too many requests). Mark permanent ones, such as a wrong card number, as **non-retryable** and let the workflow handle them; the Saga pattern covers undoing earlier steps.

### Steps must be safe to run twice
If the flight is booked but the server crashes **before the result is saved**, the replay books again. So any step that changes something must be idempotent.

- Send an **idempotency key** built from the run ID and step name, e.g. `f"{run_id}-book-flight"`. It is the same on every attempt, so the service returns the first booking.
- If the service does not support keys, check whether the booking already exists first.

### Waiting for a human
The workflow saves its state and stops, so no process runs during the wait, whether two minutes or two days. The approval is added to the journal, the engine replays, and the agent continues. Sleeping ("check the price again tomorrow") works the same way.

### Compared with saving chat history

| Point | Saving chat history | Durable execution |
|---|---|---|
| Saved | Messages | Result of every step |
| After a crash | Somebody must send the next message | Engine continues the run |
| Failed step | You write the retry code | Engine retries it |
| Long wait | You write the timer code | Engine wakes the run |
| Purpose | Remember the conversation | Finish the task |

**Checkpointing** (LangGraph) sits in between: it saves a snapshot of the full state after each step and resumes from the latest, with no replay from the top. An interrupted step still runs again, so it must be idempotent, and you must decide who notices the crash and restarts the run.

### Tools

| Tool | Form |
|---|---|
| Temporal | Open-source engine run as a separate service; your workers run workflows and activities |
| DBOS | Open-source library that saves steps in Postgres; no separate orchestration server |
| Restate | Server in front of your services that journals the steps of each call |

## Diagram(s)

### Crash and replay
```mermaid
flowchart TD
    A["Workflow reaches a step"] --> B{"Is it in the journal?"}
    B -->|"yes"| C["Return the saved result"]
    B -->|"no"| D["Run the step"]
    D --> E["Save the result to the journal"]
    C --> F["Next step"]
    E --> F
    F --> A
    D -.->|"crash"| G["New process loads the journal<br/>and starts from the top"]
    G --> A
```

## Trade-offs & Pitfalls
- **Use it when** the agent runs for many minutes to days, takes actions that must not repeat, waits for people or events, or has costly steps.
- **Skip it when** the agent answers in seconds and only reads data; just run it again.
- **Cost:** one extra database write per step, plus the deterministic rule.
- **Changing workflow code:** adding a step in the middle breaks in-progress runs, whose old journals no longer match. Engines provide a way to keep old runs on the old version.
- **It protects progress, not quality:** a wrong LLM decision is saved and replayed too, so important actions still need checks and approvals.

## Key Takeaways
- Durable execution = save every step's result, then replay the workflow after a crash.
- Workflow code decides and must be deterministic; steps act and must be idempotent.
- Every LLM call is a step, so finished calls are never paid for twice.
- The gap between doing an action and saving its result is why idempotency keys matter.
- Chat history remembers the conversation; durable execution finishes the task.
