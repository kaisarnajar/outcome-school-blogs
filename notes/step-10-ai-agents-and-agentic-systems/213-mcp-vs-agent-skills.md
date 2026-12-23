# MCP vs Agent Skills

> **Step 10: AI Agents and Agentic Systems** · ⏱️ 12 min read · [Read original](https://outcomeschool.com/blog/mcp-vs-agent-skills)

## TL;DR
MCP (Model Context Protocol) connects it to external tools and data, giving it **access**. An Agent Skill is a folder of instructions (plus optional scripts and files) teaching it to do a task well, giving it **know-how**. They complement each other rather than compete.

## Key Concepts
- **AI Agent** — a system built around an LLM that takes actions to complete a task (read files, call services, write reports).
- **MCP** — open standard (agreed set of rules) for connecting AI applications to external tools and data; introduced by Anthropic, November 2024.
- **MCP Host / Client / Server** — host is the AI app the user talks to; client sits inside the host and talks to one server; server offers tools, data or prompts.
- **Agent Skill** — a folder of instructions, scripts and reference files, loaded only when a task needs it; introduced by Anthropic, October 2025, later published as an open standard.
- **Progressive disclosure** — loading a skill in levels.

## How It Works

### The two problems
Task: "Prepare this week's sales report for the leadership team."

1. **No access** — the numbers are in the company database, which the LLM cannot see. MCP solves this.
2. **No know-how** — the LLM does not know which numbers, order, chart or mistakes to avoid. A new employee learns this from a senior or a guide. Skills solve this.

### MCP server for the sales data
```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("sales")

@mcp.tool()
def get_weekly_sales(week: str) -> list:
    """Get sales numbers for every region for the given week, like 2026-W50."""
    return sales_db.query(week)

if __name__ == "__main__":
    mcp.run()
```

- `@mcp.tool()` turns a Python function into a tool; the docstring tells the LLM what it does.
- On connecting, the host adds the tool's name, description and inputs to the prompt.
- The LLM only **recommends** `get_weekly_sales("2026-W50")`; the host calls it on the server. The LLM never runs a tool itself.
- **Advantage:** live data and real actions; one server works with every MCP-supporting host.
- **Disadvantage:** in the basic setup all tool definitions go into the prompt up front (many tokens with many servers); it gives tools, not the way to do the task well.

### Anatomy of a skill
```
weekly-sales-report/
├── SKILL.md            (required: the instructions)
├── report-template.md  (reference: exact report format)
└── scripts/
    └── make_chart.py   (draws the chart)
```

```markdown
---
name: weekly-sales-report
description: Prepares the weekly sales report for the leadership team. Use when the user asks for a weekly sales report or a sales summary.
---

# Weekly Sales Report

1. Get the sales numbers for the week.
2. Compare each region with the previous week.
3. Show the top 3 and the bottom 3 regions.
4. Run scripts/make_chart.py to draw a bar chart of all regions.
5. Write the report using the format in report-template.md.
6. Always show amounts in lakhs, rounded to 1 decimal place.
```

The **frontmatter** (between the `---` lines) holds name and description; the description says what the skill does and when to use it. The body is plain-language steps. No server: anyone who can write a clear guide for a new employee can write a skill.

### The three loading levels
1. **Startup:** only every skill's name and description (a few dozen tokens each), so many skills can be installed.
2. **Match:** the request matches a description, so the full `SKILL.md` is read.
3. **On demand:** referenced files are read only when needed; for scripts, only the **output** enters the prompt, not the code.

Running scripts needs a code-execution environment (terminal or sandbox).

### The same task, three ways
| Setup | Result |
|---|---|
| Only MCP | Right data, wrong report: different unit, no week-on-week comparison, pie chart instead of the wanted bar chart |
| Only skill | Knows the format but cannot get the numbers; asks the user to paste them |
| Both | Right data and right format |

A skill can also say which MCP tools to use and in what order.

## Diagram(s)
### Building the report with a skill and MCP
```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent (host)
    participant S as Skill folder
    participant M as MCP server
    A->>S: at startup, read names and descriptions
    U->>A: Prepare this week's sales report
    A->>S: description matches, read SKILL.md
    A->>M: get_weekly_sales("2026-W50")
    M-->>A: sales numbers
    A->>A: compare regions
    A->>S: run make_chart.py, read report-template.md
    S-->>A: bar chart and format
    A-->>U: report with amounts in lakhs
```

## MCP vs Agent Skills
| Point | MCP | Agent Skills |
|---|---|---|
| Gives | Access to tools and data | Know-how for a task |
| Is | A protocol (open standard) | A folder with `SKILL.md`, scripts, files |
| Server | Yes, must run | No |
| Loaded into prompt | All tool descriptions, usually up front | Name and description first, rest on demand |
| Author | Developer who builds the server | Anyone who writes clear instructions |
| Live systems | Yes | Only through tools the agent already has |

## Trade-offs & Pitfalls
**Use MCP when** the agent needs data it cannot reach (database, ticketing or customer system), must act elsewhere (create a ticket, send a message), or the same tools should work in many AI apps.

**Use Skills when** it has access but does the task wrongly, the task repeats with a fixed process (report, code review checklist, document format), or exact results call for a ready-made script (chart, form filling).

**Use both** to reach a system and follow your way of working.

- A skill alone cannot fetch data from a system the agent cannot access.
- Skill scripts can be risky: install only from trusted sources.

## Key Takeaways
- MCP gives access; Agent Skills give know-how.
- The LLM recommends a tool; the host calls it.
- Progressive disclosure: metadata, then `SKILL.md`, then referenced files and script output.
- Real tasks often need both: the skill orchestrates MCP tools.
