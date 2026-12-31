# How does shadow deployment work?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 12 min read · [Read original](https://outcomeschool.com/blog/shadow-deployment)

## TL;DR
Shadow Deployment runs the new version alongside the old one, feeds it a copy of the same real traffic, but never shows its output to users. The old version keeps serving users; the new one's answers are logged and studied. It lets us test on real, messy data with zero user risk, at the cost of running two versions.

## Key Concepts
- **Shadow Deployment** — new version runs in the background on copied real requests; its output is discarded or saved for study.
- **Live version** — the trusted old version whose answer goes back to the user.
- **Shadow version** — the new version; answers go to a log only.
- **Traffic copier** — sends each real request to both versions.
- **Data drift** — real-world data slowly becomes different from the training data, so a model that tested well can predict poorly in production.

## How It Works

### Why direct replacement is risky
Removing the old model (e.g. fraud detection) and putting the new one in its place exposes all users at once. The new one may be slower, crash under real load, fail for certain users, or behave badly on messy real data that test data never captured. Mistakes cost money and user trust.

### The flow
Each real request is copied to two places:
1. Old version (live) — answer returned to the user.
2. New version (shadow) — answer recorded, never returned.

Later we compare the two answers and watch the new version's speed, crashes and memory use.

Caveats: the shadow must never act in the real world (no real emails sent, no real payments charged); running two versions costs more compute.

### Step-by-step walkthrough
1. Old version serves all users and is trusted.
2. Build the new version; test on own test data (looks good, not yet trusted).
3. Deploy it in shadow mode (running but hidden).
4. For every request, send one copy to each version.
5. Old answer goes to the user; new answer goes to a log.
6. Run for hours, days or weeks depending on traffic and needed confidence.
7. Compare answers; check speed, errors, resource usage.
8. If good, promote the new version to serve users; if not, fix and retry. No user was harmed.

### Shadow deployment for ML models
Models are sensitive to the data they see, and live data drifts from training data. Old test data cannot reveal this, so the model must face real requests.

Fraud example: the old model says "not fraud" and the transaction is allowed; the shadow privately predicts "fraud". When the truth becomes known, we check who was right. If the shadow keeps catching frauds the old model missed without wrongly blocking honest users, that is strong evidence it is better.

### What we measure
- **Correctness** — how often predictions match the truth.
- **Agreement** — how often it agrees with the old version; large unexpected differences are a warning.
- **Latency** — an accurate but slow version may be unacceptable.
- **Errors and crashes** — real traffic has strange inputs never tested.
- **Resource usage** — memory and compute; too expensive is a problem even if accurate.

Since output never reaches users, we can analyze at leisure.

### Shadow vs other strategies

| Strategy | What it does | Affects users while testing? |
|---|---|---|
| Direct Replacement | Removes old, puts new live for everyone at once | Yes, all users feel problems immediately |
| Canary | Sends a small % of real users to the new version, then increases | Yes, but only a small group at first |
| Blue-Green | Two full environments; switch all traffic old to new at once | Yes, everyone at the switch moment |
| Shadow | New version on a copy of real traffic, output hidden | No, never |

Canary asks "are a few real users happy?"; Shadow asks "would it behave correctly on real traffic without any real risk?". Often combined: Shadow first, then Canary, then full rollout.

## Diagram(s)

### Request flow in shadow mode
```mermaid
flowchart TD
    A["Real user request"] --> B["Traffic copier"]
    B --> C["Old version (live)"]
    B --> D["New version (shadow)"]
    C --> E["Answer to the user"]
    D --> F["Answer saved to a log"]
    F --> G["Compare later with old answers and the truth"]
```

### Fraud detection example
```mermaid
flowchart TD
    A["Real transaction"] --> B["Old model"]
    A --> C["Shadow model"]
    B --> D["not fraud<br/>transaction goes through"]
    C --> E["fraud<br/>saved to log"]
    E --> F["Compare with the truth later"]
```

## Trade-offs & Pitfalls
- Extra cost: two versions run at once and every request goes to both.
- Not worth it for small, low-risk changes; a simpler strategy is enough.
- Shadow must have no real-world side effects (emails, payments).
- Use it when mistakes are costly (fraud, medical, payments), when test data cannot capture the real world, or when speed and stability under real load must be measured.

## Key Takeaways
- Shadow deployment = same real traffic to old and new, only the old answer reaches users.
- It gives zero user risk, unlike canary where a few real users touch the new version.
- It exposes data drift, crashes, latency and resource issues that test data misses.
- For ML, compare shadow predictions with the old model and with the eventual true outcomes.
- The shadow must never act on its answer (no emails, no charges).
- Costs extra compute, so reserve it for high-stakes changes.
- Typical rollout: Shadow, then Canary, then everyone.
- Run duration depends on traffic and required confidence (hours to weeks).
