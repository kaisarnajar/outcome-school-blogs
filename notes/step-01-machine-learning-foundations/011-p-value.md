# What is a p-value and how is it interpreted?

> **Step 1: Machine Learning Foundations** · ⏱️ 11 min read · [Read original](https://outcomeschool.com/blog/p-value)

## TL;DR
A p-value is the probability of seeing our data, or something more extreme, assuming the null hypothesis is true. A small p-value means the data would be surprising under the null, so we doubt it. It is NOT the chance that the null is true, and it says nothing about how big or useful an effect is.

## Key Concepts
- **Hypothesis** — a claim we test with data (e.g. "this coin is fair").
- **Null hypothesis (H0)** — default assumption: nothing unusual is happening.
- **Alternative hypothesis (H1)** — something unusual is happening.
- **p-value** — probability of data this extreme or more, if H0 is true; always between 0 and 1.
- **Significance level (alpha)** — cutoff chosen before the test; most common value 0.05.
- **p-hacking** — running many tests and reporting the one with a small p-value.

## How It Works
### Hypotheses
We always assume H0 is true, then check whether the data gives enough proof to reject it.

### What is a p-value?
Answers: "if the default is true, how surprising is this result?"
- Small p-value: data very surprising under H0, so we doubt H0.
- Large p-value: not surprising, so no strong reason to doubt H0.

### Coin example
Claim: coin is fair. We flip 10 times and get 10 heads.
- Chance of 10 heads = $(1/2)^{10} = 1/1024 \approx 0.001$.
- Alternative is "not fair" (either direction), so 10 tails is equally extreme, also 1/1024.

$$
p = \frac{1}{1024} + \frac{1}{1024} = \frac{2}{1024} \approx 0.002
$$

Very close to zero, so we reject H0: the coin is probably not fair.

### Interpretation and alpha
| p-value | Meaning |
|---|---|
| Very small (near 0) | Data surprising, reject the null |
| Large (near 1) | Not surprising, do not reject the null |

- If $p \le \alpha$: reject H0. If $p > \alpha$: do not reject H0.
- Coin: 0.002 is much smaller than 0.05, so reject.
- Choose alpha BEFORE running the test; choosing after seeing data is cheating and gives false results (we could always move the cutoff to get the answer we want).
- A large p-value does not prove H0 true, only that we found insufficient evidence against it.

### What a p-value is NOT
- NOT the probability that H0 is true.
- NOT the probability that the result happened by chance.
- NOT proof the result is important or useful in the real world.
- Wrong: "p = 0.03 means a 3% chance the null is true." Right: "if the null were true, there is a 3% chance of data this extreme."
- It is a statement about data under an assumption, not about the truth of the hypothesis (related to Bayes' Theorem: P(evidence given claim) differs from P(claim given evidence)).

### Machine learning example
Compare Model A (accuracy 90.0%) and Model B (90.4%). H0: no real difference. A test across many test sets (see Cross-Validation) gives p = 0.60, far above 0.05, so we do not reject H0. The small gap may be random noise; shipping B as a clear improvement would act on weak evidence.

```python
from scipy import stats
model_a = [0.90, 0.89, 0.91, 0.90, 0.90]
model_b = [0.90, 0.91, 0.90, 0.91, 0.90]
t_stat, p_value = stats.ttest_ind(model_a, model_b)
if p_value <= 0.05:
    print("Reject the null. Statistically significant.")
else:
    print("Do not reject the null.")
```
`ttest_ind` compares the two lists of scores; the p-value is compared against 0.05.

## Diagram(s)
### Decision flow of a hypothesis test
```mermaid
flowchart TD
    A["State H0 and H1"] --> B["Choose alpha before the test<br/>(commonly 0.05)"]
    B --> C["Collect data and compute p-value<br/>assuming H0 is true"]
    C --> D{"Is p <= alpha?"}
    D -->|"yes"| E["Reject H0<br/>data is surprising under H0"]
    D -->|"no"| F["Do not reject H0<br/>not enough evidence against it"]
```

## Trade-offs & Pitfalls
- **Mistake 1:** small p-value treated as proof of a big, important effect. It only means data would be surprising with no real effect; a tiny useless improvement can have a small p-value with huge data.
- **Mistake 2:** running many tests and picking the small p-value (p-hacking). Testing 20 things with no real effect gives, on average, one p below 0.05 by luck.
- **Mistake 3:** large p-value read as "no effect". The effect may exist but go undetected.
- Always separate "is the effect real" from "is it big and useful".

## FAQ
- What is p-hacking? → Running many tests and picking the small p-value; it is noise that looks significant.
- Does a large p-value prove H0? → No, only insufficient evidence against it.
- Does a small p-value mean a large effect? → No, it says nothing about size or usefulness.
- Why count both directions? → H1 allows unfairness either way, so 10 tails is as extreme as 10 heads; add both chances.
- Why choose alpha first? → Otherwise the cutoff can be moved to get the desired answer.

## Key Takeaways
- p-value = P(data this extreme or more | H0 true), between 0 and 1.
- Small p means surprising under H0, so reject H0 when $p \le \alpha$ (commonly 0.05).
- It is not the probability that H0 is true, nor that the result is chance.
- Fix alpha before looking at the data.
- Failing to reject is not proof of no effect.
- Statistical significance is not practical importance.
- Multiple testing without correction (p-hacking) produces false positives.
- In ML, use it to check whether a small accuracy gain between models is real or noise.
