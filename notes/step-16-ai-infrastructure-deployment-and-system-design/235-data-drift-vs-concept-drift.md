# How do data drift and concept drift differ?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 12 min read · [Read original](https://outcomeschool.com/blog/data-drift-vs-concept-drift)

## TL;DR
Data drift means the input data has changed while the input-to-output rule stays the same; concept drift means the rule itself has changed. Either way the real world moves away from the training data, so accuracy falls even though the model is unchanged. We monitor to detect drift and retrain on fresh data to fix it.

## Key Concepts
- **Drift** — the real world slowly moving away from the world the model learned from (its training data). The model is out of date, not broken.
- **Data drift** — the input distribution shifts to a new range; the rule is unchanged.
- **Concept drift** — the hidden rule (relationship between input and correct answer) changes, even if inputs look the same.
- **Monitoring** — continuously watching data and predictions over time.
- **Model accuracy** — how often the model is right.
- **Retraining** — teaching the model again with fresh, recent data.

## How It Works

### Data drift
- House price model trained on a small town (about 1000 sq ft houses); two years later houses are about 3000 sq ft. Inputs moved into a range the model rarely saw. The rule (bigger and better-located costs more) did not change; the model is confused only by unfamiliar inputs.
- Jacket sales model trained on winter data; summer arrives and the temperature inputs are completely different.

### Concept drift
- Spam filter learned "free money" means spam; spammers now write normal-looking friendly emails. Input looks normal, but the truth changed.
- Loan repayment model trained in a healthy economy; a recession hits and a customer with the same income and age on paper is no longer safe. Same inputs, new meaning.
- Key difference: in data drift the input changes; in concept drift the rule changes.

### Side by side
| Point | Data drift | Concept drift |
|---|---|---|
| What changes | Input data | Rule between input and output |
| Input data | Looks new and different | Often looks the same |
| Hidden rule | Stays the same | Changes |
| House price | Town builds bigger houses | New tax law changes how price is decided |
| Spam | People write longer emails | Spammers change tricks |
| Ease of noticing | Easier (input numbers shift) | Harder (input looks normal) |

Both can happen at the same time, so always watch for both.

### Detection
We do not wait for user complaints; we monitor.
- Data drift: compare new incoming data with training data. Example: average house size 1000 sq ft in training, slowly climbing to 2500 in new data is a clear signal. Statistical tools compare the shape of old vs new data; if the gap grows large, raise an alert.
- Concept drift: inputs may look normal, so watch accuracy against what really happened. Example: right 95 of 100 before, now 70 of 100, with inputs still normal, suggests concept drift.
- So: watch inputs for data drift, watch accuracy for concept drift.

### Fixing
- Main fix for both: retrain on fresh recent data.
- Data drift: add data covering the new input range (e.g. bigger houses).
- Concept drift: collect recent data with correct updated answers so the model learns the new rule (new spam tricks, new economy).
- Retrain when monitoring shows drift crossed a safe limit, or on a fixed schedule (e.g. monthly). Choice depends on how fast the world changes: a stock market model needs frequent retraining; a handwriting reader rarely.
- Related: continual learning (learning from new data without forgetting).

## Diagram(s)

### Monitoring and retraining loop
```mermaid
flowchart TD
A["Monitor<br/>watch data and accuracy"] --> B["Detect drift<br/>crossed the safe limit"]
B --> C["Retrain with fresh data"]
C --> D["Deploy updated model"]
D --> A
```

### Data drift vs concept drift
```mermaid
flowchart LR
subgraph DD["Data drift"]
i1["Input moved"] --> r1["Same rule"] --> o1["Output"]
end
subgraph CD["Concept drift"]
i2["Same-looking input"] --> r2["Rule changed"] --> o2["Different correct answer"]
end
```

## Trade-offs & Pitfalls
- Concept drift is harder to catch: inputs look fine and predictions quietly go wrong until predictions are compared with real outcomes (needs ground truth).
- Input monitoring alone misses concept drift; accuracy monitoring alone is slow to react to input shifts. Use both.
- Retraining blindly or too rarely is wasteful or stale; tie it to alerts or a schedule matched to how fast the domain changes.
- Drift does not mean the model is broken; the fix is fresh data, not a new architecture.

## Key Takeaways
- Drift = the world moves away from training data; the model is out of date, not broken.
- Data drift: input changes, rule same. Concept drift: rule changes, input may look the same.
- Data drift is easier to see; concept drift is harder and shows up as dropping accuracy.
- They can occur together, so monitor both input data and accuracy.
- Fix both by retraining on fresh data (new range for data drift, updated answers for concept drift).
- Loop: monitor, detect, retrain, deploy, monitor again.
- Retrain by schedule or on alert depending on how fast the domain changes.
