# AI Agent vs Chatbot

> **Step 10: AI Agents and Agentic Systems** · ⏱️ 13 min read · [Read original](https://outcomeschool.com/blog/ai-agent-vs-chatbot)

## TL;DR
A chatbot talks with us and replies to each message; it does not do the task. An AI Agent is an LLM-based system that takes a goal, decides the steps itself, uses tools to act on real systems, and loops until the goal is done. Chatbots are built for conversation, agents for completing tasks.

## Key Concepts
- **Chatbot** — software that converses by text or voice, replying to each message: user sends, chatbot replies, chatbot waits. It reacts one message at a time.
- **Rule-based chatbot** — fixed developer-written rules; matches the message and returns a prepared reply.
- **LLM-based chatbot** — an LLM understands the meaning and writes a natural-language reply; often connected to company documents via RAG.
- **AI Agent** — system around an LLM that takes a goal, decides steps, uses tools, keeps working until done.
- **Agent parts** — LLM (decides next step), tools (`get_order`, `issue_refund`, `send_email`), memory (what was done and returned), the loop.

## How It Works
### Rule-based chatbots
Lowercase the message, check keywords with `if`, return a fixed reply, else a fallback menu (Track order, Refund, Talk to a human).
- Pro: predictable, cheap, never says anything we did not write.
- Con: only understands planned words. "My parcel came broken and I want my money back" has no "refund", so it fails.

### LLM-based chatbots
Understands any wording. Code: `search_documents(message)`, `build_prompt(documents, history, message)`, `llm.generate(prompt)`. It only returns text and changes nothing in any system.
- Pro: understands any wording, natural replies.
- Con: can give a wrong answer that sounds correct; costs more per message than rule-based.
- Main limit: it only talks. The user still fills the form and a human processes the refund.

### AI Agent
The LLM never runs a tool; it only recommends which tool and with which input. Agent code runs it and puts the result in memory. A chatbot gives one reply per message; an agent takes many steps per request, each able to change the real world.
- Pro: completes the task end to end without user or human steps.
- Con: slower, costlier, a mistake is a wrong action in a real system.

### Same request: "My order #4521 arrived damaged. I want a refund."
- **Rule-based** — sees "refund", replies with the 30-day policy and the Returns page. Customer fills form, human checks.
- **LLM-based** — understands fully, replies politely, explains policy and form. Customer still fills form, human issues refund.
- **AI Agent** (tools `get_order`, `issue_refund`, `send_email`):
  1. `get_order` 4521 returns: phone cover, 499 rupees, delivered 3 days ago.
  2. LLM checks policy (in its instructions): within 30 days, so allowed.
  3. `issue_refund` 499 rupees returns "Refund R-332 created."
  4. `send_email` confirmation.
  5. Final reply: refund of 499 rupees issued, arrives in 5 to 7 days, email sent.
  
  Customer did nothing more.
- Limits needed: e.g. agent refunds up to 2,000 rupees by itself; larger needs human approval.

### Comparison
| Feature | Chatbot | AI Agent |
|---|---|---|
| Main job | Answer questions, converse | Complete a goal |
| How it works | One reply per message | Many steps in a loop per goal |
| Next step | User decides | Agent decides |
| Tools and actions | None or a few fixed | Tools to read data and change systems |
| Decisions | Rules, or LLM reply | Plans, acts, checks, adapts |
| Errors | Asks user to retry | Reads error, tries another way |
| Risk | Wrong answer | Wrong action (wrong refund) |
| Cost per request | Lower | Higher (many LLM calls) |
| Example | Explains refund policy | Checks order, issues refund |

The line is blurry: some chatbots use one fixed tool (web search, book a table), giving agent-like features, and agents can chat. Test: who decides the steps, and does it change anything in the real world? User decides and system only replies means chatbot; system decides and acts toward a goal means agent.

## Diagram(s)
### Chatbot flow vs agent loop
```mermaid
flowchart TD
subgraph CB["Chatbot"]
U["User message"] --> R["Chatbot replies"]
R --> WT["Waits for next message"]
WT --> U
end
subgraph AG["AI Agent"]
G["Goal from user"] --> L["LLM decides next step"]
L --> T["Agent code runs the tool"]
T --> M["Result added to memory"]
M --> L
L -->|"goal done"| F["Final reply"]
end
```

### Refund request handled by an agent
```mermaid
sequenceDiagram
participant C as Customer
participant L as LLM
participant A as Agent code
C->>L: Order 4521 damaged, want refund
L->>A: Recommend get_order 4521
A->>L: Delivered 3 days ago, 499 rupees
L->>A: Recommend issue_refund 499
A->>L: Refund R-332 created
L->>A: Recommend send_email
A->>L: Email sent
L->>C: Refund issued, email sent
```

## Trade-offs & Pitfalls
- Use a **chatbot** when users mostly ask questions (timings, pricing, policies), predictability matters and wrong-action risk must be zero, flow is simple (collect name and phone), or low cost at high volume is needed.
- Use an **AI Agent** when the user wants a task done, data spans many systems (orders, payments, email), the next step depends on the previous result, and saved human effort justifies cost and care.
- Common combo: chatbot handles conversation and simple questions, hands task requests (refund, booking change) to an agent with the right tools and limits.
- Agents take real actions: set limits and human approval for bigger actions.
- Related blogs: LLM vs AI Agent; AI Agent vs Agentic AI (many agents on a bigger goal).

## Key Takeaways
- Chatbot is built for conversation; agent is built for completing tasks.
- Rule-based: cheap and predictable but only knows planned keywords.
- LLM-based: understands any wording but can sound correct while wrong, and only talks.
- Agent = LLM + tools + memory + loop; the LLM recommends, agent code runs tools.
- Agents cost more and are slower because of many LLM calls.
- Agent risk is a wrong action, chatbot risk is a wrong answer; cap agent authority and add human approval.
- Deciding question: who decides the steps, and does it change the real world?
- Many companies combine both: chatbot front, agent for tasks.
