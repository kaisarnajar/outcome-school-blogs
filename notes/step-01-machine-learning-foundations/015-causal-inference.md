# How does Causal Inference work?

> **Step 1: Machine Learning Foundations** · ⏱️ 7 min read · [Read original](https://outcomeschool.com/blog/causal-inference)

## TL;DR
Causal inference is the science of finding out whether one thing truly causes another, and by how much. It works by estimating the missing counterfactual ("what would have happened otherwise"), either with a randomized experiment or, when that is impossible, by controlling for confounders in observational data.

## Key Concepts
- **Causal inference** — goes beyond correlation: if we change this, will that change because of it? Example: did a discount cause the extra sales, or would they have happened anyway?
- **Counterfactual** — the "what would have happened otherwise" story, the opposite of what actually happened.
- **Fundamental problem of causal inference** — we can never observe both worlds for the same person at the same time, so one outcome is always hidden.
- **Randomized experiment** — random split into treatment and control groups; the gold standard.
- **Observational data** — data where people chose for themselves whether to take the treatment.
- **Confounder** — a third factor affecting both who gets the treatment and the result (e.g. age affects both smoking and disease).
- **Matching** — for each treated person, find an almost identical untreated person and compare.

## How It Works

### The counterfactual
- World 1 (real): patient takes medicine, gets better. World 2 (counterfactual): same patient, no medicine, outcome unknown.
- True effect = result in World 1 minus result in World 2. If the patient would have stayed sick without it, the medicine caused the recovery.

### The fundamental problem
We only see one of the two worlds. So the whole job of causal inference is to estimate the missing counterfactual.

### Gold standard: randomized experiment
1. Take many people and split them into two groups at random.
2. Treatment group gets the medicine, control group does not.
3. Compare average results: effect = treatment result - control result.

Random split makes the groups similar in every way on average (age, health, etc.), so the control group acts as the counterfactual. Any difference beyond what random chance explains comes from the treatment (p-value checks whether a difference is real or chance).

### When we cannot experiment
Too expensive, too slow, or unethical (e.g. cannot force people to smoke for years). We use observational data, where groups are not fair to compare directly because smokers differ from non-smokers in age, lifestyle, etc. (confounders).

### Controlling for confounders
- **Matching:** treated person (age 40, healthy, active) vs matched untreated person (same traits). Matching removes the effect of the confounders matched on; if all important confounders are matched, the remaining difference is the treatment effect.
- **Difference-in-differences:** compares how two groups change over time.
- **Instrumental variables:** use a special outside factor to untangle the cause.
- Each is a different way to estimate the missing counterfactual.

### Where it is used
- Medicine: does a treatment truly cure?
- Economics and policy: did a policy (e.g. minimum wage change) help?
- Business: did a feature or discount increase sales?
- Product testing: A/B tests are randomized experiments.

## Diagram(s)

### Choosing a way to estimate the counterfactual
```mermaid
flowchart TD
    Q["Did X cause Y?"] --> H["Counterfactual is hidden<br/>(fundamental problem)"]
    H --> D{"Can we run an experiment?"}
    D -->|"yes"| R["Randomized experiment<br/>treatment vs control"]
    D -->|"no"| O["Observational data"]
    O --> C["Control for confounders"]
    C --> M["Matching"]
    C --> DD["Difference-in-differences"]
    C --> IV["Instrumental variables"]
    R --> E["Estimated causal effect"]
    M --> E
    DD --> E
    IV --> E
```

## Trade-offs & Pitfalls
- Experiments can be too costly, slow, or unethical.
- Observational groups are unfair to compare directly because of confounders.
- Matching only removes confounders you matched on; unmatched ones still bias the result.

## FAQ
- Same as correlation? → No; correlation only says things move together, causal inference asks if changing one changes the other, and by how much.
- Is an A/B test causal inference? → Yes, it is a randomized experiment; control acts as the counterfactual.
- What is observational data? → Existing data where people chose their own treatment; used when experiments are not feasible.

## Key Takeaways
- Causal inference asks whether X causes Y and by how much, not just whether they co-move.
- Effect = outcome in the real world minus outcome in the counterfactual world.
- The counterfactual can never be observed directly, so it must be estimated.
- Randomization makes groups comparable, so control stands in for the counterfactual.
- Without experiments, control for confounders via matching, difference-in-differences, or instrumental variables.
- A/B tests are randomized experiments.
