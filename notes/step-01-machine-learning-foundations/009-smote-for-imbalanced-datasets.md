# How does SMOTE handle imbalanced datasets?

> **Step 1: Machine Learning Foundations** · ⏱️ 10 min read · [Read original](https://outcomeschool.com/blog/smote-for-imbalanced-datasets)

## TL;DR
SMOTE (Synthetic Minority Oversampling Technique) balances a dataset by creating new, artificial minority examples, each placed on the line between a real minority point and one of its nearest minority neighbors. Unlike plain copying, the new points are not identical to real ones, so the model learns the general pattern instead of memorizing. It is used only on training data.

## Key Concepts
- **Imbalanced dataset** — one group has far more examples than another (e.g. 9,900 normal vs 100 fraud transactions out of 10,000).
- **Majority / minority class** — the large group / the small group (normal / fraud).
- **Synthetic** — artificially created, not real. **Oversampling** — increasing the number of examples.
- **Random oversampling** — naive approach: copy existing minority examples until the groups are equal.
- **Overfitting** — model works on seen examples but fails on new, unseen data.
- **Interpolation** — creating a new value that sits between two known values.
- **k_neighbors** — how many nearest minority neighbors SMOTE considers when picking point B.

## How It Works

### Why imbalance is a problem
- The model learns almost everything about "normal" and almost nothing about "fraud".
- A lazy model predicting "normal" for all 10,000 transactions gets 99% accuracy but catches zero fraud, the one job that matters.
- So accuracy misleads on imbalanced data (use measures from the confusion matrix instead).

### Naive approach and why it fails
- Random oversampling repeats the 100 fraud examples (99 copies each) to reach 9,900.
- Thousands of identical copies make the model memorize those exact points, so it overfits.

### SMOTE step by step
Analogy: a new house can be built anywhere on the road between two existing houses; it is not a copy of either but fits between them.
1. Pick one minority example, point A.
2. Find A's nearest minority neighbors and randomly pick one, point B.
3. Draw an imaginary line between A and B.
4. Place a new synthetic point N at a random position on that line.
5. Repeat until the minority class matches the majority class.

### Visual idea
- With features amount and time of day, A and B are real fraud points; N lies on the line between them and is a new believable fraud example, not a copy.
- Before SMOTE: a few scattered real minority points. After: gaps between them are filled with synthetic points, so the minority region is dense and the model can learn its shape.

### In code (imbalanced-learn, works with scikit-learn)
```python
from imblearn.over_sampling import SMOTE
from collections import Counter

print("Before:", Counter(y))            # {0: 9900, 1: 100}
smote = SMOTE(k_neighbors=5, random_state=42)
X_balanced, y_balanced = smote.fit_resample(X, y)
print("After:", Counter(y_balanced))   # {0: 9900, 1: 9900}
```
- `k_neighbors=5`: look at the 5 nearest minority neighbors when choosing B. `random_state=42`: repeatable result.
- `fit_resample` generates the synthetic points and returns the balanced dataset (fraud 100 to 9,900).

## Diagram(s)

### SMOTE generation loop
```mermaid
flowchart TD
    A["Pick minority point A"] --> B["Find nearest minority neighbors"]
    B --> C["Randomly pick neighbor B"]
    C --> D["Place synthetic point N<br/>on the line A to B"]
    D --> E{"Minority as large<br/>as majority?"}
    E -->|"no"| A
    E -->|"yes"| F["Balanced training set"]
```

## Trade-offs & Pitfalls
- Apply SMOTE only on the training data, after splitting; never on test data, which must stay real to measure true performance.
- Works best on numeric features since it draws lines between points; for categories (colors, city names) a line is meaningless. For mixed numeric and categorical data use SMOTENC.
- It assumes the space between two nearby minority points is also minority. If minority and majority are heavily mixed, it can place points inside the majority region; Borderline-SMOTE, or SMOTE plus a cleaning step such as SMOTETomek, can help.

## FAQ
- Before or after splitting? → After, on training data only.
- Categorical features? → Not directly; use SMOTENC for mixed data.
- When does it create bad examples? → When classes overlap heavily; use Borderline-SMOTE or SMOTETomek.
- What does k_neighbors control? → How many nearest minority neighbors are candidates for B (5 means pick one of the 5 closest).

## Key Takeaways
- Imbalanced data makes accuracy misleading (99% accuracy, zero fraud caught).
- SMOTE = Synthetic Minority Oversampling Technique: oversample the minority with new interpolated points.
- Random oversampling copies points and causes overfitting; SMOTE creates new points between neighbors.
- Each synthetic point sits at a random position on the line between a minority point and one of its nearest minority neighbors.
- Apply only to training data, never test data.
- Numeric features only; SMOTENC for mixed data.
- Overlapping classes can yield bad points; consider Borderline-SMOTE or SMOTETomek.
