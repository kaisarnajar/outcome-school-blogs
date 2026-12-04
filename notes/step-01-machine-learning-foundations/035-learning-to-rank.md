# How does learning to rank work?

> **Step 1: Machine Learning Foundations** · ⏱️ 15 min read · [Read original](https://outcomeschool.com/blog/learning-to-rank)

## TL;DR
Learning to rank uses machine learning to learn the best order for search results from real examples instead of hand-set rules. Each result is described by numeric features, the model learns how much each feature counts from labeled past searches, then results are sorted by predicted score. It is the standard way to order results in search, shopping, streaming, and maps.

## Key Concepts
- **Ranking** — ordering items from best to worst for a given query; position matters because most people only look at the first few results.
- **Learning to rank** — machine learning applied to the specific job of ordering results; the computer learns the right mix of signals itself.
- **Training data** — one example is a full set of results for a single search, each with a label.
- **Label** — relevance score, e.g. 0 = not relevant, 1 = somewhat, 2 = very relevant.
- **Feature** — a single measurable fact about a result (title match, word count, popularity via links, age in days, distance in km).
- **NDCG** — ranking quality measure giving more credit for correct top positions; closer to 1 means closer to perfect.

## How It Works

### Why simple sorting fails
- Sorting by a single number (word count) is weak: a spam, old, or wrong-city page can repeat "pizza" 100 times (BM25 is a smarter word-based score).
- Hand-made rules (title match up, popular up, recent up a little, far down) give many signals but we do not know how much each counts. With hundreds of signals and a mix that changes by search type, hand-guessing is impossible.
- Learning to rank lets the computer decide point values (e.g. title match 5, popularity 3) from thousands of past examples.

### Training data and labels
Example for "running shoes": A has label 2, B label 0, C label 1, so the perfect order is A, C, B. Label sources:
- **Human raters** — slow and costly but very accurate.
- **User behavior** — clicks are hints; if many skip result 1 and click result 3, then 3 was better.

### Features
Each result becomes a row of numbers, e.g. A: [title match 1, count 8, popularity 90, age 5, distance 2]; B: [0, 2, 10, 400, 30]. Feature quality decides ranking quality; weak signals give weak ranking.

### Three approaches
| Approach | Looks at | Question | Notes |
|---|---|---|---|
| Pointwise | One result | What is this result's score? | Simple (like grading each sheet alone); but ranking is about order, so exact scores are harder than needed and the full list is missed |
| Pairwise | Two results | Which comes first? | Matches ranking well; very popular and works well in practice |
| Listwise | Whole list | What is the best order for all? | Most direct match to the goal; most advanced |

### Worked example (pointwise, "coffee shop")
1. Features: A [title 1, popularity 80, distance 1], B [1, 40, 10], C [0, 90, 2].
2. Learned model scores: A 9.0, B 6.0, C 5.5 (it learned title match and closeness are very valuable, popularity helps a little).
3. Sort high to low: A, B, C.

### How the model learns
During training it sees many labeled past searches. Each time its order is wrong it adjusts feature weights a little (gradient descent), looping until the order is good enough.

### Measuring quality
- Top positions matter most, so weight them more (NDCG).
- Reward finding relevant results early as you go down the list.
- Higher score means better order; used to compare models and as targets for training.

### Where used
Web search, online shopping, streaming and video recommendations, job/flight/hotel sites, maps and local search.

## Diagram(s)

### Ranking pipeline and training loop
```mermaid
flowchart TD
    A["Raw results: A, B, C"] --> B["Features: numbers per result"]
    B --> C["Learned model scores<br/>A 9.0, B 6.0, C 5.5"]
    C --> D["Sort by score high to low"]
    D --> E["Final order: A, B, C"]
    C -.->|"training: compare with correct order"| F{"Order good enough?"}
    F -->|"no"| G["Adjust feature weights a little"]
    G --> C
    F -->|"yes"| H["Weights are good, stop"]
```

## Trade-offs & Pitfalls
- Human labels are accurate but slow and costly; click labels are cheap but only hints.
- Pointwise is simple but optimizes exact scores rather than order.
- Listwise is most direct but most advanced.
- Weak features cap ranking quality.

## Key Takeaways
- Ranking is ordering results; position matters since few users look past the top.
- Hand-set signal weights do not scale; learning to rank learns them from labeled examples.
- One training example is a whole list of results for one query, with relevance labels.
- Features turn results into numbers; their quality bounds ranking quality.
- Pointwise scores one item, pairwise compares two, listwise optimizes the whole list; pairwise is very popular.
- Training loop: produce order, compare with correct, adjust weights, repeat.
- NDCG rewards correct top positions; closer to 1 is better.
- Labels come from human raters or user clicks.
