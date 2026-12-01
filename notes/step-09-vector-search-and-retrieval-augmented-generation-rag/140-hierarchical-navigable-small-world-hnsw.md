# How does HNSW work?

> **Step 9: Vector Search and Retrieval-Augmented Generation (RAG)** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/hierarchical-navigable-small-world-hnsw)

## TL;DR
HNSW finds the most similar vectors in a huge collection quickly. It links each vector to its nearby neighbors in a graph and stacks several graphs in layers: sparse top layers give long jumps, the full bottom layer gives careful local steps (like flight, then highway, then local road). It is approximate but fast, with high recall.

## Key Concepts
- **Embedding / vector** — list of numbers for text, image, or song; similar meaning means close vectors.
- **Similarity search** — find the vectors closest to a query vector (its nearest neighbors), using a distance (smaller = more similar).
- **Brute force** — measure distance to every vector; exact but too slow.
- **ANN (Approximate Nearest Neighbor)** — find almost always the true closest vectors, far faster (often hundreds or thousands of times).
- **Recall** — fraction of true nearest neighbors found (0.95 = 95 of 100).
- **Graph** — nodes (vectors) connected by edges to close nodes.
- **Greedy search** — keep moving to the neighbor closest to the query until none is closer.
- **Skip list** — sorted list with express lanes on top that skip many items.
- **HNSW** — Hierarchical Navigable Small World: multi-layer graph, introduced by Malkov and Yashunin (2016).
- **M, efConstruction, efSearch** — the three tuning settings.

## How It Works

### Problem and ANN
Example: fruits as [sweetness, size]: Apple [7,4], Mango [9,5], Watermelon [6,10], Lemon [1,3]; new fruit [8,5] has nearest neighbor Mango. Real embeddings have hundreds or thousands of numbers. Uses: RAG retrieval, recommendations, similar images. Brute force on 100M vectors of 1000 numbers means 100M distance calculations per search, too slow for millisecond answers. ANN trades an occasional miss for big speed. HNSW is a popular ANN method, used in vector databases and libraries such as FAISS and Qdrant.

### Idea 1: graph of neighbors
Each vector is a node linked to a few closest nodes. Greedy search:
1. Start at an entry point.
2. Measure distance to the query for all its neighbors.
3. Move to the closest neighbor.
4. Repeat; stop when no neighbor is closer. That node is the answer.
Only neighbors of nodes on the path are checked (like asking directions street by street).

### Problems with a single graph
- Too many small steps: crossing the collection needs a very long path.
- Getting stuck in a local minimum: greedy stops where no neighbor is closer though the true closest is elsewhere.
Need big jumps first, small careful steps last.

### Idea 2: layers from skip lists
Skip list on 1..100: Layer 2 (1, 50, 100), Layer 1 (1, 25, 50, 75, 100), Layer 0 (all). To find 73: jump to 50 on top, next stop too far, drop to layer 1 (75 too far), drop to layer 0 and walk 50 to 73. Like express and local trains. HNSW makes each layer a graph instead of a list.

### HNSW structure
- Small World: any two points reachable in a few hops. Navigable: simple greedy steps find the way without a global map. Hierarchical: layers from small top to full bottom.
- Layer 0 holds every vector; higher layers hold fewer; a vector in a higher layer also appears in all layers below.
- Layer assignment is random (coin-toss style): every vector in layer 0, a smaller share in layer 1, smaller still in layer 2.
- Top layers: few nodes spread widely, so edges are long jumps. Bottom: all nodes, short edges.

### Search
1. Start at the fixed entry point in the top layer.
2. Greedy search in this layer until no neighbor is closer.
3. Go down one layer, starting from the stopped node.
4. Repeat greedy search, descend again.
5. In layer 0, search carefully: keep a list of the best candidates (size efSearch) and explore their neighbors too.
6. Return the closest k from that list.
Few hops on top layers reach the right area; the candidate list greatly reduces local-minimum risk.

### Adding a vector
1. Pick a random top layer (most get only layer 0).
2. From the top entry point, greedy-descend to the new vector's top layer.
3. From that layer down to layer 0, find its closest nodes per layer using a candidate list of size efConstruction.
4. Connect to up to M good neighbors per layer.
5. If a neighbor has too many connections, drop its weakest.
If the new vector's layer is higher than all before, it becomes the new entry point. Neighbor choice prefers different directions rather than just the plain closest, so roads lead many ways and the graph stays navigable.

### Settings
| Setting | Meaning | Effect |
|---|---|---|
| M | Neighbors per node per layer (layer 0 usually 2 x M); common 8-64, default 16 | Bigger: better recall, more memory, slower build |
| efConstruction | Candidates while inserting; common 100-400 | Bigger: better graph, slower build; not direct search speed |
| efSearch | Candidates kept in layer 0 search; must be at least k | Bigger: better recall, slower search; changeable at query time, no rebuild |

Tuning: recall 0.90, want 0.97: raise efSearch first; if not enough, rebuild with bigger M or efConstruction.

### Code (hnswlib)
```python
index = hnswlib.Index(space='l2', dim=128)
index.init_index(max_elements=10000, ef_construction=200, M=16)
index.add_items(data, np.arange(10000))
index.set_ef(50)                       # efSearch
labels, distances = index.knn_query(data[:1], k=5)
```
`l2` is squared straight-line distance (same ranking as plain). Querying with an indexed vector returns its own id first, distance 0.

### Brute force vs HNSW
| Point | Brute force | HNSW |
|---|---|---|
| Search | Check every vector | Hop through layered graph |
| Speed on huge data | Very slow | Very fast |
| Result | Exact | Approximate, high recall |
| Extra memory | None | Stores graph edges |
| Build time | None | Needs graph building |
| Tunable | No | M, efConstruction, efSearch |
| Best for | Small collections | Medium to very large |

## Diagram(s)

### Descending the layers during search
```mermaid
flowchart TD
E["Entry point<br/>top layer"] --> L2["Layer 2: greedy search<br/>big jump"]
L2 --> L1["Layer 1: greedy search<br/>medium jump"]
L1 --> L0["Layer 0: search with<br/>efSearch candidate list"]
L0 --> R["Return closest k vectors"]
```

### Inserting a new vector
```mermaid
flowchart TD
N["New vector"] --> C["Random top layer<br/>coin toss"]
C --> D["Greedy descent from entry point<br/>to its top layer"]
D --> S["Per layer down to 0:<br/>search with efConstruction"]
S --> K["Connect to up to M neighbors"]
K --> P{"Neighbor has too many<br/>connections?"}
P -->|"yes"| X["Remove weakest edges"]
P -->|"no"| Z["Done"]
X --> Z
```

## Trade-offs & Pitfalls
Advantages:
- Very fast; search time grows slowly with collection size.
- High recall, often above 0.95 with sensible settings.
- Add new vectors anytime without rebuilding.
- Trade speed vs accuracy at search time via efSearch.

Disadvantages:
- Heavy memory: stores vectors and all edges, usually in RAM (bigger M means more).
- Building for huge collections takes time.
- Deletion is tricky: usually only marked deleted, graph gets less tidy.
- Filtering (e.g. "products under 500 rupees") is not natural and needs extra tricks.

FAQ
- Is it exact? No; ANN, may miss a true neighbor, but recall often above 0.95.
- Why memory heavy? Vectors plus up to M edges per layer (2 x M at layer 0), in RAM.
- Add without rebuild? Yes; deletes are the hard part.
- Improve recall? Raise efSearch; then bigger M or efConstruction with rebuild.

## Key Takeaways
- HNSW = layered neighbor graph: sparse top layers for long jumps, dense bottom layer for precise local search.
- Idea comes from skip lists (express vs local trains).
- Search: greedy per layer going down, then efSearch candidate list in layer 0.
- Insert: random layer, search with efConstruction, connect to M neighbors, prune extras.
- M and efConstruction shape the graph (rebuild needed); efSearch is the live speed/recall knob.
- Approximate with recall often above 0.95, far faster than brute force.
- Costs: RAM, build time, awkward deletes and filtering.
