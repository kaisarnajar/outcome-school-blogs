# MCP vs A2A

> **Step 10: AI Agents and Agentic Systems** · ⏱️ 13 min read · [Read original](https://outcomeschool.com/blog/mcp-vs-a2a)

## TL;DR
MCP (Model Context Protocol) and A2A (Agent2Agent Protocol) are open standards for AI agents. MCP is **agent-to-tool**: it connects an agent to tools and data. A2A is **agent-to-agent**: it lets agents discover each other, hand over tasks and collaborate. A multi-agent system typically uses both.

## Key Concepts
- **Tool** — a function doing one fixed job, input to output; no thinking or questions (`get_weather("Goa")` returns "32°C, sunny"). Like a calculator on your desk.
- **Agent** — given a goal, it decides the steps, can take time, ask questions, use its own tools and return a result ("Book me a flight to Goa next Friday under ₹8,000"). Like a colleague from another team.
- **MCP** — open standard for connecting AI apps to tools and data; Anthropic, November 2024.
- **A2A** — open standard for agents from different companies and frameworks to work together; Google, April 2025, later given to the Linux Foundation so no single company controls it.

## How It Works

### MCP
Parts: **Host** (app or agent the user talks to), **Client** (inside the host, talks to one server), **Server** (offers things to the host). A server offers **Tools** (do something), **Resources** (readable data: a file, a database record) and **Prompts** (ready-made templates).

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("weather")

@mcp.tool()
def get_weather(city: str) -> str:
    """Get the current weather for a city."""
    return weather_api.current(city)

if __name__ == "__main__":
    mcp.run()
```

Flow:

1. Host connects and gets the tool list with descriptions and inputs.
2. Host sends the user's message and tool list to the LLM.
3. LLM recommends a tool and input (`get_weather`, "Goa").
4. Host calls it; the server runs it and returns "32°C, sunny".
5. Host sends the result to the LLM, which writes the reply.

The LLM never runs a tool itself. A tool call is short and fixed, with known behavior and output.

### A2A
The travel assistant wants a flight; the airline has its own booking agent, built with a different framework and LLM. A2A is their common language.

**Roles:** **Client Agent** asks for help (travel assistant); **Remote Agent** does the work (airline agent).

**Main ideas:**
- **Agent Card** — JSON describing the agent: name, abilities, address, how to log in.
- **Task** — unit of work with a state: `submitted`, `working`, `input-required`, `completed`, `failed`, `canceled`.
- **Message** — one conversation turn, made of **parts** (text, files, structured data).
- **Artifact** — final output (booking confirmation, document).

The remote agent is **opaque**: the client cannot see its LLM, tools or memory; it only sends a task and gets the result, keeping each company's internals private.

### A booking over A2A
**1. Discover** — read the card at a well-known address, e.g. `https://airline.com/.well-known/agent-card.json`:

```json
{
  "name": "Airline Booking Agent",
  "description": "Searches and books flights on our airline.",
  "url": "https://airline.com/a2a",
  "version": "1.0.0",
  "capabilities": { "streaming": true },
  "skills": [
    { "id": "book-flight", "name": "Book a flight",
      "description": "Find and book flights for given cities, dates, and budget." }
  ]
}
```

`url` is where tasks are sent.

**2. Send** — JSON-RPC over HTTP (calling a method on another server using JSON):

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "message/send",
  "params": {
    "message": {
      "role": "user",
      "messageId": "msg-001",
      "parts": [
        { "kind": "text", "text": "Book a flight from Delhi to Goa on 25 Dec, under ₹8,000." }
      ]
    }
  }
}
```

The role is `user` because the message comes from the client's side. `parts` carries the request.

**3. Work** — a task is created, state `working`, for seconds to hours; the client gets streamed updates or a notification when done.
**4. Ask** — state `input-required`: "7 AM for ₹6,500 and 6 PM for ₹7,800. Which one?"
**5. Reply** — in the same task: "7 AM."
**6. Finish** — books, state `completed`, returns a confirmation artifact.

So A2A is a conversation about a task, not one function call.

### Travel assistant using both
"Plan my trip to Goa next Friday. Book a flight under ₹8,000 and tell me the weather." Weather is a fixed job, so MCP. Flight needs searching, comparing, asking and booking, so A2A. The airline agent searches and books through its own MCP tools, invisible to the assistant. Reply: "Your 7 AM flight to Goa is booked for ₹6,500. The weather will be sunny, around 32°C."

## Diagram(s)
### MCP to tools, A2A between agents
```mermaid
flowchart TD
    U["User"] --> T["Travel Assistant Agent"]
    T -->|"MCP"| W["Weather MCP Server"]
    T -->|"A2A"| B["Airline Booking Agent"]
    B -->|"MCP"| D["Airline's own database"]
```

## MCP vs A2A
| Point | MCP | A2A |
|---|---|---|
| Connects | Agent to tools and data | Agent to agents |
| Introduced by | Anthropic, Nov 2024 | Google, Apr 2025, now Linux Foundation |
| Other side | Tool with one fixed job | Agent that plans and decides |
| Main unit | Tool call: input and output | Task with states, messages, artifacts |
| Duration | Usually short | Short or very long, even hours |
| Back-and-forth | No: one call, one result | Yes: remote agent can ask |
| Discovery | Host asks server for tool list | Client reads Agent Card |
| Visibility | Inputs and outputs are clear | Remote agent is opaque |

## Trade-offs & Pitfalls
- **Use MCP** to fetch data or take a fixed action (read a file, query a database, call an API), when the job is short with clear input and output, and you control the tool or it is offered as an MCP server.
- **Use A2A** to hand over a whole task, when it is long or needs conversation, or the other agent belongs to another team or company (different framework or LLM).
- **Use both** in many-agent systems.

## Key Takeaways
- MCP is agent-to-tool; A2A is agent-to-agent; they are complementary.
- MCP servers expose tools, resources and prompts.
- A2A: Agent Card, Task, Message (parts), Artifact, over JSON-RPC on HTTP.
- `input-required` enables multi-turn tasks; remote agents are opaque.
