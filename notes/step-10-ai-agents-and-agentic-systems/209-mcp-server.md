# What is an MCP Server and How Do You Build One?

> **Step 10: AI Agents and Agentic Systems** · ⏱️ 12 min read · [Read original](https://outcomeschool.com/blog/mcp-server)

## TL;DR
An MCP Server is a normal program that exposes tools, data, or prompts to AI applications using the Model Context Protocol. We build one by writing ordinary functions, marking them as tools with the MCP SDK, and running the server so a host can connect. MCP turns an M x N integration problem into M + N.

## Key Concepts
- **MCP (Model Context Protocol)** — open standard for connecting AI applications to external tools and data; introduced by Anthropic in Nov 2024; like USB-C for AI apps.
- **MCP Server** — program exposing tools/data/prompts in MCP format; contains no AI itself.
- **Host** — the AI app the user uses (Claude Desktop, ChatGPT, VS Code); sends messages to the LLM.
- **Client** — part inside the host that talks to exactly one server (3 servers = 3 clients).
- **JSON-RPC** — message format between client and server.
- **Transports** — stdio (host starts a local server process; talk via stdin/stdout) and Streamable HTTP (remote server over HTTP).
- **Tools** — functions the LLM can ask to run; can take actions and change things.
- **Resources** — read-only data loaded as context (file content, table structure).
- **Prompts** — ready-made prompt templates the user picks from a menu.

## How It Works

### The problem MCP solves
An LLM alone only reads and writes text. Without MCP, each app connects to each tool in a custom way: 3 apps x 4 tools = 12 connections, and the same GitHub connector is rewritten per app. With a common language: 3 + 4 = 7 pieces of work, each tool written once and each app supporting MCP once.

### What a server can offer
A GitHub server reads issues and creates PRs; a file system server reads/writes files; a database server runs queries. Most servers mainly offer tools. See also MCP vs API: a server usually wraps a normal API.

### What happens when the LLM uses a tool
Example: "What is the weather in Delhi?" with a Weather MCP Server.
1. On start, the client asks the server for tools via `tools/list`; the server returns each tool's name, description, input format (e.g. `get_weather(city)`).
2. Host sends the question plus the tool list to the LLM.
3. LLM picks `get_weather` and replies with name and input `{ "city": "Delhi" }`.
4. The LLM does not run it; the host passes it on and the client sends `tools/call` to the server.
5. Server runs the real function and returns e.g. "32°C and sunny".
6. Host gives the result to the LLM, which writes the final answer.

The LLM only recommends the tool and input; host and server do the work.

### Building a Notes server in Python
Install: `pip install "mcp[cli]"`. File `notes_server.py`:
```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("notes")
notes = []

@mcp.tool()
def add_note(text: str) -> str:
    """Save a new note with the given text."""
    notes.append(text)
    return f"Saved note number {len(notes)}."

@mcp.tool()
def list_notes() -> str:
    """Return all the saved notes."""
    if not notes:
        return "There are no notes yet."
    return "\n".join(f"{i + 1}. {n}" for i, n in enumerate(notes))

if __name__ == "__main__":
    mcp.run(transport="stdio")
```
- `FastMCP("notes")` creates the server (high-level SDK part).
- `notes` list is in-memory for the example; a real server uses a file or database.
- `@mcp.tool()` marks a function as a tool.
- The docstring becomes the tool description; the LLM reads it to decide when to use the tool, so write it clearly.
- Type hints become the input format automatically.
- `mcp.run(transport="stdio")` lets a local host start and talk to it.
- The SDK handles `tools/list` and `tools/call` for us.

### Testing and connecting
- Test first with MCP Inspector: `npx @modelcontextprotocol/inspector python notes_server.py`; click "List Tools" and run each tool with custom input.
- Claude Desktop: add to `claude_desktop_config.json` under `mcpServers` -> `notes` with `"command": "python"` and `"args": ["/full/path/to/notes_server.py"]`. Use full paths (host does not start from our project folder); if `mcp` is in a virtualenv, use that environment's python path.
- Restart; "Save a note: buy milk tomorrow" makes the LLM recommend `add_note`, the host asks permission, the client calls the server. "What are my notes?" triggers `list_notes`.
- The same server works with any MCP host, unchanged.

## Diagram(s)

### Host, clients, and servers
```mermaid
flowchart TD
    H["Host (e.g. Claude Desktop)"] --> C1["MCP Client 1"] --> S1["GitHub MCP Server"]
    H --> C2["MCP Client 2"] --> S2["File System MCP Server"]
    H --> C3["MCP Client 3"] --> S3["Weather MCP Server"]
```

### Tool call flow
```mermaid
sequenceDiagram
    participant U as User
    participant H as Host
    participant L as LLM
    participant S as MCP Server
    S->>H: tools/list reply (at startup)
    U->>H: What is the weather in Delhi?
    H->>L: Question + tool list
    L->>H: Use get_weather with city Delhi
    H->>S: tools/call get_weather
    S->>H: 32C and sunny
    H->>L: Tool result
    L->>H: Final answer
    H->>U: It is 32C and sunny in Delhi
```

## Trade-offs & Pitfalls
- Vague docstrings lead the LLM to misuse or skip tools.
- Config needs full paths (and the venv python) or the host fails to start the server.
- In-memory state in the example is lost on restart.
- Tools can change things, so hosts ask user permission.

## Key Takeaways
- MCP replaces M x N custom integrations with M + N.
- An MCP Server has no AI; it is plain functions described in MCP format.
- Host runs the LLM, one client per server, server does the real work.
- The LLM only recommends a tool call; the host/client executes it via `tools/call`.
- Three offerings: tools (actions), resources (read-only context), prompts (templates).
- stdio for local servers, Streamable HTTP for remote ones; messages are JSON-RPC.
- With FastMCP, decorator + docstring + type hints produce the tool definition.
- Test with MCP Inspector before connecting to a host.
