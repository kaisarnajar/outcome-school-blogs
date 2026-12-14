# How does t-SNE visualize high-dimensional data?

> **Step 1: Machine Learning Foundations** · ⏱️ 13 min read · [Read original](https://outcomeschool.com/blog/t-sne)

## TL;DR
t-SNE places every item as a dot on a flat 2D map so that similar items sit close together and different items sit far apart. It converts similarities into probabilities in both the original space and the map, then repeatedly pulls and pushes dots until the two match. A t-distribution on the map fixes the crowding problem. Use it to explore clusters, not to measure exact distances.

## Key Concepts
- **Dimension** — one number describing an item (height = 1, plus weight = 2, plus age, income, steps = 5).
- **High-dimensional data** — each item described by many numbers (hundreds or thousands; a photo has one per pixel).
- **Dimensionality reduction** — turn many numbers per item into a few while keeping important relationships: similar items stay close, different items stay far.
- **t-SNE** — t-Distributed Stochastic Neighbor Embedding; nonlinear method that makes readable 2D pictures; its main aim is to keep neighbors as neighbors.
- **Linear vs nonlinear** — a linear method (e.g. PCA) flattens in a straight way, like a shadow, and may lose shape; a nonlinear one bends and stretches to keep neighbors together, so it reveals clusters a linear method misses.
- **Perplexity** — chosen number telling t-SNE roughly how many close neighbors each item attends to (neighborhood size).
- **Crowding problem** — squeezing into 2D leaves too little room, so neighbors pile up in the center.
- **t-distribution (heavy tails)** — ruler for map similarity that still gives reasonable similarity to far-apart items.

## How It Works

### The problem
We can only see up to 3 dimensions, so 100 numbers per customer cannot be viewed directly. We need to squeeze 100 numbers to 2 so we can plot items and spot similar ones.

### Steps
1. **Measure similarity in the original space** — for every pair, close items get high similarity, far items low. These are turned into probabilities: if we pick one item, the chance another is its neighbor (high for close, low for far).
2. **Place all items randomly on a 2D map** — a mess at first.
3. **Measure similarity on the map** using dot positions.
4. **Compare and fix** — where the two similarities mismatch, move dots: pull together items that should be close but are far, push apart items that should be far but are close.
5. **Repeat many times** — the map settles into tight groups of similar items, far from different ones.

### Perplexity
| Value | Effect |
|---|---|
| Small (e.g. 5) | Cares about about 5 nearest neighbors; fine local detail, but may break the picture into too many tiny groups |
| Large (e.g. 50) | Wider neighborhood; shows bigger structure but may blur small details |

Common range 5 to 50. Try a few values and pick the clearest picture for the use case.

### Crowding problem and the fix
- In high dimensions an item has many neighbors at a comfortable distance; a flat sheet lacks room, so everything crowds into the center as one blob.
- t-SNE uses two rulers: one for the original space and a more forgiving one, the t-distribution (the "t" in the name), for the map.
- Heavy tails still give reasonable similarity to far items, so moderately different items can sit much farther apart on the map while matching original similarity. Non-neighbors get pushed away and groups spread out, giving clean readable maps.

### Example (scikit-learn)
```python
model = TSNE(n_components=2, perplexity=30, random_state=42)
points_2d = model.fit_transform(digits.data)   # (1797, 2)
```
Handwritten digits: 1797 images, 64 numbers each, reduced to 2. Plotted, we see ten groups (one per digit 0-9) with only a few dots in the wrong group.

## Diagram(s)

### t-SNE optimization loop
```mermaid
flowchart TD
    A["High-dimensional data"] --> B["Similarities to probabilities<br/>(original space)"]
    A --> C["Random 2D placement"]
    C --> D["Similarities on map<br/>(t-distribution)"]
    B --> E{"Do they match?"}
    D --> E
    E -->|"no"| F["Pull close or push apart dots"]
    F --> D
    E -->|"yes"| G["Final 2D map with clusters"]
```

## Trade-offs & Pitfalls
- Mainly a tool for looking, not measuring: trust which dots group together, but not gap sizes or exact distances (they change with settings).
- Slow on very large datasets.
- Results vary slightly between runs because of random starting positions.
- Perplexity needs tuning.

## Key Takeaways
- t-SNE maps high-dimensional items to 2D so neighbors stay neighbors.
- It is nonlinear, so it finds clusters a linear method like PCA can miss.
- Algorithm: compute original similarities, randomly place dots, compute map similarities, pull/push to match, repeat.
- Perplexity is the neighborhood size (typically 5 to 50): small gives fine detail, large gives big structure.
- The t-distribution's heavy tails give extra room and solve the crowding problem.
- Trust cluster membership, not distances between clusters.
- Different runs can differ because of random initialization.
