# MCP vs CLI

> **Step 10: AI Agents and Agentic Systems** · ⏱️ 13 min read · [Read original](https://outcomeschool.com/blog/mcp-vs-cli)

## TL;DR
MCP and CLI are two ways to give an AI agent outside tools. With a CLI, the agent writes and runs terminal commands (git, gh) like a developer; with MCP, it calls tools that an MCP server describes in a structured format. CLI suits coding agents with popular tools; MCP suits internal tools and places with no terminal.

## Key Concepts
- **AI Agent** — system around an LLM that takes actions (read files, call services, fix code). The LLM only produces text; it recommends a tool and input, and the agent runs it and returns the result.
- **CLI** — using a program by typing text commands (for example `git status`, `gh pr list --state open`, `kubectl get pods`); output is text.
- **MCP (Model Context Protocol)** — open standard, introduced by Anthropic in November 2024, for one common way to connect AI apps to tools and data.
- **MCP Host** — the AI app the user talks to (desktop app, code editor). **MCP Client** — piece inside the host talking to one server. **MCP Server** — program offering tools, data, or prompts.
- **Tool description** — name, description, and inputSchema (inputs, types, required ones, enums).

## How It Works
### Agent tool loop
LLM recommends tool + input, agent runs it, result goes back to the LLM, LLM decides next step. The LLM never runs a tool itself. Two ways to offer tools: a terminal (CLI) or tool lists from MCP servers.

### CLI approach
The agent gives the LLM one tool, `run_command`. Question: "Which pull requests are open?"
1. LLM recommends `run_command` with `gh pr list --state open`.
2. Agent runs it and gets text (`#42 Fix login bug`, `#41 Add dark mode`).
3. Output goes back to the LLM.
4. LLM replies with the two open PRs.

- The LLM knows popular CLIs (git, gh, docker, kubectl) from training data; for unknown commands it runs `--help` (e.g. `gh pr list --help`) and reads it.
- Pipes join commands: `gh pr list --state open --json title | jq length` gives the LLM just a number.
- **Advantages:** no extra description needed for known CLIs; one tool gives thousands of commands (small prompt); pipes filter large output before the LLM sees it; reuses the developer's existing login.
- **Disadvantages:** needs a terminal on a real machine (browser chat apps have none); can run dangerous commands (e.g. deleting files) with full developer access, so strict permissions and approvals are needed; plain text in a different style per tool; no training data for internal tools, so the LLM relies on help text.

### MCP approach
A tool example: `list_pull_requests` with inputSchema requiring `owner` and `repo`, and `state` limited to `open`, `closed`, `all`. A server can run locally or remotely; remote servers use OAuth so the user grants limited account access.
1. At startup the host connects to the GitHub MCP server and gets tools with descriptions and schemas.
2. Host sends question and tool list to the LLM.
3. LLM recommends `list_pull_requests` with `{owner, repo, state: "open"}`.
4. Host calls the tool via the MCP client; server returns structured data (number, title).
5. Result goes back to the LLM, which answers.

- **Advantages:** clear descriptions and exact inputs let the LLM use unseen tools, including internal ones; structured output; works without a terminal (chat, browser, desktop apps); each tool does one fixed job, so easier control; one server works with every MCP host.
- **Disadvantages:** all tool descriptions and schemas go into the prompt (many tokens with many tools, even unused ones); someone must build and run the server; no pipe-like joining, so every result returns to the LLM even if large.

### Same task both ways
- **"Count open PRs with no reviewer":** CLI uses `gh pr list --state open --json number,reviewRequests | jq '[.[] | select(.reviewRequests | length == 0)] | length'`; one step, LLM gets one number (like 3). With MCP, the full list returns and the LLM checks and counts itself; with 200 PRs all 200 enter the prompt. CLI wins.
- **Internal leave system, browser chat app:** CLI has no terminal and the LLM does not know the system. With MCP, an `apply_leave` tool (start_date, end_date, reason) works in any host with OAuth login. MCP wins.

### MCP vs CLI
| Point | CLI | MCP |
|---|---|---|
| What the LLM sees | One terminal tool | List of tools with schemas |
| How the LLM knows it | Training data and `--help` | Server's tool descriptions |
| Prompt tokens | Very few | Grows with tool count |
| Output | Plain text, many styles | Structured data |
| Joining steps | Yes, pipes | No, each result returns to LLM |
| Needs terminal | Yes | No |
| Browser apps | No | Yes |
| Login | Machine's existing login | OAuth for remote servers |
| Control | Hard, any command can run | Easier, one fixed job per tool |
| Best for | Popular dev tools locally | Internal tools, non-developer apps, remote access |

### When to use which
- **CLI:** coding agent on a developer machine; tool has a popular CLI; filtering or joining with pipes; keep prompt small.
- **MCP:** chat or browser app with no terminal; internal system unknown to the LLM; fixed safe actions with permissions and OAuth; same tools across many AI apps.
- Many coding agents support both: CLI for common dev tools, MCP for services without a good CLI or needing safe structured access.

### FAQ
- Does MCP replace the CLI? No; both are used together.
- CLI in a browser chat app? No, no terminal; use MCP.
- Why more tokens in MCP? All tool schemas are sent, and every result (even large) returns to the LLM; the CLI has one tool and pipes filter output.
- Unknown CLI command? Run `--help`, read it, write the right command.

## Diagram(s)
### Two ways an agent uses tools
```mermaid
flowchart LR
    U["User question"] --> LLM["LLM recommends tool and input"]
    LLM --> AG["Agent runs the tool"]
    AG -->|"CLI path"| T["Terminal: run_command<br/>gh, git, jq pipes"]
    AG -->|"MCP path"| M["MCP client to MCP server<br/>tool with inputSchema"]
    T -->|"plain text"| R["Result back to LLM"]
    M -->|"structured data"| R
    R --> LLM
```

## Trade-offs & Pitfalls
- CLI: needs a terminal, risky full-access commands (require permissions and approvals), inconsistent text output, weak for internal tools.
- MCP: token cost of tool schemas, server must be built and run, large results always pass through the LLM.

## Key Takeaways
- The LLM only recommends tools; the agent runs them, via either a terminal or MCP.
- CLI gives one `run_command` tool and relies on training data plus `--help`.
- MCP gives described, schema-checked tools that work with any MCP host without a terminal.
- Pipes make CLI efficient for filtering large output; MCP returns everything to the LLM.
- MCP costs more prompt tokens as tools grow.
- Use CLI for popular dev tools on local machines; MCP for internal tools, browser apps, OAuth, and controlled actions.
- They are complementary; many coding agents use both.
