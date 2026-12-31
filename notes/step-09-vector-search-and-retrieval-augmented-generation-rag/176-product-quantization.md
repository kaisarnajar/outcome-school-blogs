# How does Product Quantization work?

> **Step 9: Vector Search and Retrieval-Augmented Generation (RAG)** · ⏱️ 20 min read · [Read original](https://outcomeschool.com/blog/product-quantization)

## TL;DR
Product Quantization (PQ) compresses each vector into a tiny code of byte ids by splitting it into sub-vectors and replacing each with the id of its nearest centroid from a per-position codebook (built with k-means). Distances to a full-precision query are computed with precomputed lookup tables, so scoring is just look-ups and additions. Combined with an inverted index (IVF), millions of vectors fit in RAM and are searched fast, at the cost of a little accuracy.

## Key Concepts
- **Vector search / nearest neighbor search** — find stored vectors closest to a query vector (closest = most similar in meaning).
- **ANN (Approximate Nearest Neighbor)** — accept almost-closest answers for much higher speed, since exact checking of millions is too slow.
- **Quantization** — replace a value from a large set with the nearest value from a small fixed set, saving memory.
- **Product** — quantize separate pieces independently, then combine.
- **Sub-vector** — fixed-position slice of a vector.
- **Codebook / centroid** — small list of representative sub-vectors for one position; each representative is a centroid (center of a group of similar sub-vectors).
- **k-means** — groups points into k clusters, placing a centroid at each cluster's center; common k = 256.
- **PQ code** — the compressed vector: a short list of centroid ids, 1 byte each.
- **Asymmetric distance** — full query vs compressed stored vector.
- **IVF (Inverted File)** — groups vectors into buckets so only likely buckets are searched.
- **FAISS** — Meta's vector search library offering IVF+PQ as a ready-made index.

## How It Works

### The memory problem
- 10 million vectors x 768 floats x 4 bytes = 3072 bytes (about 3 KB) per vector, so about 30 GB total.
- Too large and costly for RAM, and reading it all per search is slow.
- Simply storing each number in 1 byte gives only 4x shrink (768 bytes per vector), still too big.

### Core idea
1. Split each vector into sub-vectors (fixed positions). Example: 8 numbers (32 bytes) becomes 4 sub-vectors of 2 numbers: [0.12, 0.84], [0.05, 0.91], [0.33, 0.47], [0.66, 0.20].
2. For each position, learn a codebook of 256 centroids.
3. Replace each sub-vector with the id of its closest centroid.

### Building codebooks (training, done once)
- Analogy: standard clothing sizes (S, M, L, XL) stand in for every customer.
- Collect all sub-vectors at position 1 across the dataset, run k-means with k = 256, save the 256 centroids as codebook 1. Repeat for each position; each gets its own codebook.
- Why 256: ids run 0 to 255, which fits exactly in 1 byte.

### Encoding a vector
- Example: ids 37, 142, 8, 219 gives code [37, 142, 8, 219] = 4 bytes instead of 32, which is 8x smaller.
- Real case: 768 numbers into 96 sub-vectors at 1 byte each = 96 bytes instead of 3072, which is 32x smaller. 30 GB becomes under 1 GB.

### Searching with the asymmetric distance table
1. Split the query (kept uncompressed, so no detail is lost on the query side) into the same sub-vectors.
2. For each position, compute (squared, so parts can be added) distances from the query sub-vector to all 256 centroids of that codebook, giving one precomputed table per position.
3. For each stored code, look up each id in its matching table and add: e.g. 0.05 + 0.31 + 0.12 + 0.40 = 0.88. No heavy math per vector.
- One small cost per query to build tables, then scoring millions of vectors is cheap look-ups and additions.

### Adding an inverted index (IVF)
- Even cheap look-ups over all 10 million vectors is a lot. Analogy: go to the cooking section of a library instead of reading every book.
- Run k-means on the full vectors (not sub-vectors) to get bucket centroids (e.g. a few thousand); assign each vector to the nearest bucket.
- At query time find the few nearest bucket centroids and search only those buckets, scoring compressed vectors with the distance tables.
- IVF cuts how many vectors are looked at; PQ makes each one small and cheap. FAISS provides this; you set sub-vector and bucket counts.

## Diagram(s)

### Compressing one vector
```mermaid
flowchart TD
    A["Vector: 8 floats<br/>32 bytes"] --> B["Split into 4 sub-vectors"]
    B --> C1["Sub-vector 1"]
    B --> C2["Sub-vector 2"]
    B --> C3["Sub-vector 3"]
    B --> C4["Sub-vector 4"]
    C1 --> D1["Codebook 1: nearest centroid id 37"]
    C2 --> D2["Codebook 2: nearest centroid id 142"]
    C3 --> D3["Codebook 3: nearest centroid id 8"]
    C4 --> D4["Codebook 4: nearest centroid id 219"]
    D1 --> E["PQ code: 37, 142, 8, 219<br/>4 bytes"]
    D2 --> E
    D3 --> E
    D4 --> E
```

### IVF + PQ search
```mermaid
flowchart TD
    Q["Query vector (full precision)"] --> I["Find nearest few buckets<br/>(IVF)"]
    Q --> T["Build distance tables<br/>one per position"]
    I --> S["Score compressed codes in those buckets<br/>table look-ups + add"]
    T --> S
    S --> R["Return closest vectors"]
```

## Trade-offs & Pitfalls
| What we gain | What we give up |
|---|---|
| Much less memory, millions of vectors fit in RAM | Small accuracy drop, centroids are approximate |
| Fast search via table look-ups | Risk of missing the exact closest vector |
| Lower cost at scale | One-time training step to build codebooks |

- Tuning: more sub-vectors or more centroids per codebook gives higher accuracy but larger codes; fewer saves memory but loses accuracy.
- Often acceptable for large systems to lose a little accuracy to search millions in milliseconds.

## Key Takeaways
- PQ = split vector into sub-vectors, quantize each to the nearest centroid id, store the ids.
- Codebooks (256 centroids per position via k-means) are trained once; 256 ids fit in 1 byte.
- Example: 768 floats (3072 bytes) becomes 96 bytes (32x smaller); 30 GB becomes under 1 GB.
- Search uses asymmetric distance: query stays full precision, precomputed tables turn scoring into look-ups and additions.
- IVF narrows search to a few buckets; IVF+PQ is the common production combo (e.g. FAISS).
- PQ is approximate: trades a bit of accuracy for large memory and speed gains, tunable via sub-vector and centroid counts.
