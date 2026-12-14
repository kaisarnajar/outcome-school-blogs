# How does a Support Vector Machine (SVM) work?

> **Step 1: Machine Learning Foundations** · ⏱️ 20 min read · [Read original](https://outcomeschool.com/blog/support-vector-machine-svm)

## TL;DR
A Support Vector Machine (SVM) separates groups by drawing the boundary that keeps them as far apart as possible (the maximum margin). Only a few edge points, the support vectors, decide that boundary. A soft margin tolerates a few mistakes, and the kernel trick lets it draw curved boundaries cheaply. It is strong on clean, medium-sized problems.

## Key Concepts
- **Feature** — one measurable property of an item (e.g. weight, skin roughness). Each item becomes a point (vector) on a chart.
- **Decision boundary** — the line the SVM uses to decide a point's group. With 2 features it is a line, with 3 a plane, with more a **hyperplane**.
- **Margin** — the empty gap between the boundary and the closest points of each group. SVM picks the widest, so it is a **maximum margin classifier**.
- **Support vectors** — points on the margin edge that hold the boundary in place. Removing a far point changes nothing, moving a support vector shifts the boundary.
- **Hard margin** — zero mistakes allowed. **Soft margin** — a few deliberate mistakes allowed for a wider, sensible boundary.
- **C** — how many mistakes are allowed.
- **Kernel** — function that measures similarity and fixes the boundary shape. **Kernel trick** — computes results as if points were lifted to a higher space, without actually moving them.
- **Gamma** — RBF kernel setting for boundary smoothness.
- **Overfitting** — fitting noise instead of the real pattern: good on training data, bad on new data.

## How It Works

### Separating data and the boundary
- Fruits (apples vs oranges) described by weight and roughness form two clusters on a chart.
- A straight line between the clusters is the decision boundary: a new point is classified by the side it lands on.
- Many lines separate the data. A line close to the points is risky, since a slightly different fruit lands on the wrong side. We need a line far from both groups.

### The margin
- Margin = gap between boundary and the closest points of each group, with the boundary exactly in the middle.
- A wide margin gives safety: new points can shift a bit and still stay on the correct side, so the SVM is more reliable on unseen data.
- The best line is not just one that separates, but one that separates with the widest gap.

### Support vectors
- Most points are far away and do not affect the boundary. Only edge points matter.
- Few support points carry the whole decision, so the final model stays compact.

### Numeric example (1 feature, weight in hundreds of grams)
Oranges: 2, 3. Apples: 7, 8.
1. Closest points across groups: 3 (orange) and 7 (apple), the support vectors.
2. Boundary in the middle: (3 + 7) / 2 = 5.
3. Margin: 5 - 3 = 2 and 7 - 5 = 2, so 2 on each side.

Rule: weight < 5 is orange, > 5 is apple. New fruit of weight 4 is an orange.

### Soft margin and C
- A single odd point (e.g. a heavy orange inside the apple area) would force a hard margin to squeeze narrow or twist, so it fits noise (overfitting).
- A soft margin accepts a few points on the wrong side to keep the margin wide.
- **Large C** — avoid mistakes, narrow margin, tight fit, higher overfitting risk.
- **Small C** — allow more mistakes, wider margin, more general, usually better on new data.
- Tune C per use case (see the Bias-Variance Tradeoff).

### Kernel trick
- Some data has no straight-line split, e.g. apples in the center with oranges as a ring around them.
- Idea: lift the points into a higher space (e.g. add a height by distance from center, so apples float above oranges) where a flat boundary works.
- Actually lifting every point and doing the math would be slow and expensive. A kernel gives the same result without moving the points, so the SVM draws curved boundaries on the original chart with cheap calculations.

### Common kernels
| Kernel | What it does | When to use |
|---|---|---|
| Linear | Straight boundary | Data already linearly separable (simplest, fastest) |
| Polynomial | Curved boundaries | Groups need a gentle curve |
| RBF (Gaussian) | Flexible, rounded boundaries | Most popular default for complex non-linear data |

- **Gamma (RBF)**: small gives a smooth, simple boundary, large gives a wiggly boundary hugging the points. Very large gamma overfits, so tune carefully.

### Code (scikit-learn)
`svm.SVC(kernel="rbf", C=1.0, gamma="scale")`, then `fit(X_train, y_train)` and `predict`. Example: X_train = [[2,1],[3,2],[7,8],[8,7]], labels 0 = orange, 1 = apple. Predicting [4, 3] prints `[0]` (orange). `fit` finds the support vectors and best boundary. `gamma="scale"` lets the library pick gamma.

### Where SVM is used
Spam detection, image classification, face detection, text categorization, medical diagnosis (tumor harmful or harmless), handwriting recognition.

## Diagram(s)

### How an SVM chooses and adapts its boundary
```mermaid
flowchart TD
    A["Labeled points in feature space"] --> B{"Separable by a straight line?"}
    B -->|"yes"| C["Many separating lines exist"]
    B -->|"no"| K["Kernel trick: act as if lifted to higher space"]
    K --> C
    C --> D["Pick line with the widest margin"]
    D --> E["Support vectors on the margin edge fix the boundary"]
    E --> F{"Overlapping or noisy points?"}
    F -->|"yes"| G["Soft margin: tune C"]
    F -->|"no"| H["Hard margin"]
    G --> I["Classify new point by its side"]
    H --> I
```

## Trade-offs & Pitfalls
| Advantages | Disadvantages |
|---|---|
| Clean, reliable boundary when groups have clear gaps | Slow to train on very large datasets |
| Works well with a very large number of features | Needs careful tuning of kernel, C and gamma |
| Curved boundaries via the kernel trick | Hard to explain with a complex kernel (see Explainable AI) |
| Compact model, depends only on support vectors | Sensitive to feature scale, so scale features first |

- Large C or large gamma risks overfitting.
- Strong choice for clean, medium-sized problems.

## FAQ
- What does C do? → Controls allowed training mistakes: large C means a narrow margin and overfitting risk, small C means a wider margin and better generalization.
- What does gamma do? → Smooth (small) vs wiggly (large) RBF boundary, very large overfits.
- Why scale features? → SVM is sensitive to scale, so a feature with huge numbers can confuse it.
- Good for very large datasets? → No, training gets slow, but it handles many features well.

## Key Takeaways
- SVM draws the decision boundary with the maximum margin, so it is a maximum margin classifier.
- Only support vectors (points on the margin edge) decide the boundary, and moving far points changes nothing.
- A wide margin generalizes better to unseen data.
- Soft margin plus C trades mistakes for a wider margin: large C risks overfitting, small C is more general.
- The kernel trick gives the benefit of a higher dimension without computing it, enabling curved boundaries.
- Linear for separable data, RBF as the common default, and gamma controls RBF wiggliness.
- Scale features and tune kernel, C and gamma, as SVM is slow on huge datasets.
