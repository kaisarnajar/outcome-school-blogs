# How does the Agent-to-Agent (A2A) Protocol work?

> **Step 10: AI Agents and Agentic Systems** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/agent-to-agent-protocol-a2a)

## TL;DR
A2A is an open protocol that lets AI agents from different companies discover each other (via an Agent Card), send work as messages, and track it as Tasks with a defined life cycle, returning results as Artifacts. It runs on HTTP, JSON and JSON-RPC 2.0, with streaming (SSE) and push notifications for long-running work. It complements MCP: MCP connects agents to tools, A2A connects agents to agents.

## Key Concepts
- **AI agent** — LLM-based system that understands a goal, plans and acts.
- **A2A Protocol** — open protocol for discovering agents, sending them work and getting results, regardless of company or framework. Introduced by Google in April 2025, later donated to the Linux Foundation.
- **Built on** — HTTP + JSON; JSON-RPC 2.0 (method name + inputs as JSON; newer versions also allow gRPC and plain HTTP/JSON); SSE (server keeps sending updates over one open connection).
- **Opaque agents** — no sharing of internal memory, prompts or tools; only capabilities and results are shared.
- **Client agent** — needs help and sends the request. **Remote agent (A2A server)** — does the work. One agent can be client in one conversation and remote in another.
- **Agent Card** — small JSON "business card": name, description, skills, endpoint, how to authenticate.
- **Message** — one turn of communication; role user (client) or agent (remote).
- **Part** — one piece of content: text, file (inline or link), or data (structured JSON).
- **Task** — unit of work with its own id and status.
- **Artifact** — final result of a task (confirmation, report, image), made of parts.
- **contextId** — groups related tasks and messages into one conversation.
- **Webhook** — web address where the client receives calls from the remote agent.

## How It Works

### The problem
- Different companies build specialist agents (flight, hotel, payment, HR) on different frameworks and servers. A client does not know where they live, what they do, how to call them, or how to get results that take hours.
- Without a standard, every pair needs custom code: 10 agents need up to 45 connections, and each new agent adds more (like a different plug in every country).

### Step 1: Discovery with the Agent Card
- Published at a well-known address, e.g. `https://hotel-agent.example.com/.well-known/agent-card.json`.
- Fields: `name`, `description`, `version`, `url` (where to send requests), `capabilities` (streaming, pushNotifications), `defaultInputModes` / `defaultOutputModes`, `skills` (id, name, description, tags), `securitySchemes`.
- Field names vary by version (e.g. newer versions list endpoints in `supportedInterfaces`).
- The client reads the card and decides whether this is the agent it needs.

### Step 2: Sending a message
- JSON-RPC request: `jsonrpc: "2.0"`, `id` (matches reply to request), `method: "SendMessage"` (older: `message/send`), `params.message` with `role`, unique `messageId`, `parts` (e.g. a text part "Book a hotel in Delhi from 10 to 12 March, under 5000 rupees per night.").
- Latest version writes role as `ROLE_USER`.

### Step 3: Tasks and life cycle
- Quick questions can get a direct message reply; real work creates a Task.
- Reply contains `id` (task id, used to check or cancel), `contextId`, `status.state` (e.g. working). Latest version uses long names like `TASK_STATE_WORKING`.
- States:
  - submitted — received; working — doing the work.
  - input-required — needs more info (e.g. "Breakfast included?"); client replies with a message carrying the same task id and the task continues.
  - auth-required — needs extra permission.
  - Terminal: completed, failed, canceled (by client), rejected (agent refused).
- The client can fetch status any time by id, or cancel.

### Messages, Parts, Artifacts
- Messages are for talking (questions, instructions, replies); Artifacts are for results (actual output). Parts let agents exchange files and forms, not just text.

### Long-running work (3 ways)
1. **Polling** — client repeatedly asks for status; simple but wasteful.
2. **Streaming** — client sends a streaming request; remote keeps the connection open and pushes SSE updates (working, found 3 hotels, artifact, completed).
3. **Push notifications** — for very long tasks; client gives a webhook, remote calls it on important events (like leaving your phone number at a repair shop).

### End-to-end example (business trip to Delhi, 10 to 12 March)
1. User asks the assistant to plan the trip.
2. Assistant reads the flight and hotel Agent Cards (skills "book flight", "book hotel").
3. Sends a message to the flight agent, which creates a task.
4. At the same time sends one to the hotel agent, which creates a task and streams updates.
5. Hotel agent goes input-required (breakfast?); assistant answers from saved preferences.
6. Both reach completed; ticket and booking confirmation return as artifacts.
7. Assistant combines and reports.

### A2A vs MCP
| Point | MCP | A2A |
|---|---|---|
| Connects | Agent to tools and data | Agent to other agents |
| Other side | Simple, predictable functions | Independent agents that think and plan |
| Conversation | Call and result | Back-and-forth, can ask questions |
| Long-running work | Mostly quick calls | Built in: task states, streaming, push |
| Introduced by | Anthropic | Google |

- They work together: a hotel agent can use MCP internally for its booking database and A2A to talk to the assistant.

## Diagram(s)

### Client and remote agent flow
```mermaid
sequenceDiagram
    participant C as Client agent
    participant R as Remote agent
    C->>R: GET agent-card.json (discovery)
    R-->>C: Agent Card (skills, url, auth)
    C->>R: SendMessage (text part)
    R-->>C: Task (id, contextId, state working)
    R-->>C: input-required (question)
    C->>R: Message with same task id (answer)
    R-->>C: Task completed + Artifact
```

### Task life cycle
```mermaid
stateDiagram-v2
    [*] --> submitted
    submitted --> working
    working --> input_required
    working --> auth_required
    input_required --> working
    auth_required --> working
    working --> completed
    working --> failed
    working --> canceled
    working --> rejected
    completed --> [*]
    failed --> [*]
    canceled --> [*]
    rejected --> [*]
```

## Trade-offs & Pitfalls
- Works well when: agents come from different teams or companies; tasks are long or need back-and-forth; agents should be swappable without rewriting code; internals must stay private.
- Limits:
  - If all logic lives in one program, A2A only adds network calls and complexity.
  - Trust is hard: protocol says how to talk to an agent, not whether its results are good.
  - Errors propagate along a chain of agents.
  - Protocol is young; field names and features change between versions.

## Key Takeaways
- A2A standardizes agent-to-agent discovery, messaging and task handling, avoiding N-squared custom integrations (10 agents = up to 45 links).
- Agent Card at `/.well-known/agent-card.json` advertises skills, endpoint, capabilities and auth.
- Roles: client agent asks, remote agent works; an agent can be both.
- Task states: submitted, working, input-required, auth-required, completed, failed, canceled, rejected.
- Messages carry parts (text, file, data); results come back as artifacts.
- Long work: polling, SSE streaming, or webhook push notifications.
- Agents are opaque; built on HTTP, JSON, JSON-RPC 2.0, SSE; Google launched it (April 2025), now Linux Foundation.
- MCP is agent-to-tool, A2A is agent-to-agent; they complement each other.
