# What is Spec-Driven Development (SDD) with AI?

> **Step 11: Agentic Engineering and Agent Frameworks** · ⏱️ 15 min read · [Read original](https://outcomeschool.com/blog/spec-driven-development-sdd)

## TL;DR
In SDD we first write what we want in a spec, then an AI coding agent creates the plan, code and tests from it, and the code is checked against the spec. Decisions are made before the code exists and saved in the project, so every session and teammate reads the same ones.

## Key Concepts
- **AI coding agent** — a system built around an LLM that can read the project, write code and run commands.
- **Spec (specification)** — a document describing how the software must behave.
- **Plan** — how it will be built; **tasks** — small, separately reviewable steps.
- **Acceptance criteria** — checks (situation + expected result) that decide the feature is complete.
- **Vibe coding** — building through chat, accepting output and correcting with prompts without studying the code.
- **TDD** — write a failing test first, then code that passes it.

## How It Works

### The problem with direct prompting
"Add discount coupons to the checkout page" leaves questions open: two coupons per order? expiry? discount above the total? reuse? The agent often does not ask; it picks an answer.

- Decisions are made **silently**.
- Decisions are **not saved**: corrections stay in the chat, and next week's session knows nothing.

Like an architect's drawing approved before building: moving a wall on paper takes a minute, in a finished house weeks. Writing requirements first is an old practice; it matters again because code now takes minutes, so **deciding what it must do** is the slow part.

### A good spec

| Part | Role | Coupon example |
|---|---|---|
| Why | Purpose, so the agent makes better small choices | Customers leave at checkout |
| Behavior | Answers the open questions | One coupon per order, once per customer, has expiry, price never below 0 |
| Acceptance criteria | Testable completion checks | See below |
| Out of scope | Stops unrequested work | Coupons for selected products only |

Criteria use the "WHEN ..., THE SYSTEM SHALL ..." form:

- Expired coupon → show "This coupon has expired".
- Already used → show "Already used".
- Second coupon applied → replace the first.
- Discount bigger than total → price is 0.

The spec says **what and why**, never how: no language, table or class names.

### From spec to code (four steps, review between each)
1. **Spec** — the agent drafts it: "Do not write any code yet. Draft a spec with the behavior, the acceptance criteria, and what is out of scope. List every question that you need me to answer." We answer and correct.
2. **Plan** — from the spec and existing code: `coupons` table, `coupon_usage` table (who used which), price function.
3. **Tasks** — T1 create tables, T2 write price tests, T3 write price calculation (test before code), T4 block reused coupons (straight from the spec rule), T5 checkout box and error messages.
4. **Implement** — one task at a time, run tests after each, finally check against the criteria.

Review catches errors early: a plan with no place to record coupon usage is a one-line fix, versus finding it after the feature is built.

### Criteria become tests
- Expired: coupon expiring 2026-01-31, used 2026-02-01 on total 100 → price stays 100, message matches the spec word for word.
- Floor: discount 50 on total 30 → price 0.

```python
def apply_coupon(total, coupon, today):
    if today > coupon["expires_on"]:
        return total, "This coupon has expired"
    return max(total - coupon["discount"], 0), "Coupon applied"
```

Each line traces to a spec line (`if` → expiry, `max(..., 0)` → floor), which speeds up review.

### When the requirement changes (two coupons per order)
Do not start with the code:

1. Change the rule in the spec ("up to two coupons").
2. Update the criteria: a second coupon no longer replaces the first; a third must show an error.
3. Agent updates plan and tasks.
4. Agent updates code and tests.

Changing only the code leaves a wrong spec, and a later session can bring the old behavior back.

### Three levels of SDD

| Level | Spec after the build | On a change six months later | Note |
|---|---|---|---|
| Spec-first | Not maintained | Write a new spec | Easiest start |
| Spec-anchored | Kept, updated with code | Edit same spec, then code | Long-lived features; needs discipline |
| Spec-as-source | Only thing people edit | Edit spec, regenerate code | Most demanding |

Spec-as-source needs strong tests, since an LLM can produce different code from the same spec on two runs.

### SDD vs vibe coding vs TDD

| Point | Vibe coding | TDD | SDD |
|---|---|---|---|
| Comes first | Prompt | Failing test | Spec |
| Decisions live in | Chat | Tests | Spec file |
| One cycle | One prompt | One small behavior | One feature |
| Main check | Looks right | Test passes | Acceptance criteria met |
| Best for | Quick experiments | Precise logic | Features with many decisions |

SDD and TDD combine: acceptance criteria become the tests written first.

### Tools
No special tool is needed: keep spec, plan and tasks as markdown files.

- **GitHub Spec Kit** — open-source; adds specify, plan, tasks, implement steps to your existing agent.
- **Kiro** (AWS) — creates `requirements.md`, `design.md`, `tasks.md` per spec.

## Diagram(s)

### SDD flow with review gates
```mermaid
flowchart TD
    S["Spec: what and why"] -->|"review"| P["Plan: how"]
    P -->|"review"| T["Tasks: small steps"]
    T -->|"review"| C["Code and tests"]
    C --> V{"Meets the spec?"}
    V -->|"no"| C
    V -->|"yes"| D["Done"]
    D -->|"requirement changes"| S
```

## Trade-offs & Pitfalls
- **Use when:** many rules and a wrong guess is costly; work spans many sessions or people; software is maintained for long.
- **Skip when:** the change is tiny (typo, color), or you are exploring (prototype first, then write the spec).
- A wrong spec gives wrong software; review it carefully.
- Passing tests prove the code matches the spec, not that the spec is right.
- The agent can still miss a spec line, so tests and code review stay.
- A stale spec misleads the agent, which treats it as true.
- Long documents cost reading time: a short, carefully reviewed spec beats a long skimmed one.

## Key Takeaways
- SDD: spec, plan, tasks, code and tests, with review between each.
- The spec holds what and why; the plan holds how.
- It fixes silent and unsaved decisions.
- Each acceptance criterion should become a test.
- Change the spec first, then the code.
- Levels: spec-first, spec-anchored, spec-as-source.
