# Vector Database vs Relational Database

> **Step 9: Vector Search and Retrieval-Augmented Generation (RAG)** · ⏱️ 12 min read · [Read original](https://outcomeschool.com/blog/vector-database-vs-relational-database)

## TL;DR
A relational database stores rows and columns and finds data by exact match, filters, and ranges using SQL. A vector database stores embeddings with metadata and finds data by similarity of meaning, approximately but fast. Real applications usually use both.

## Key Concepts
- **Relational database** — tables of rows and columns connected by relations; queried with SQL (PostgreSQL, MySQL).
- **Vector** — list of numbers. An **embedding** is a vector from an embedding model, trained so similar meaning gives close vectors.
- **Vector database** — stores id, vector, and metadata (name, category, price) and finds the most similar vectors (Qdrant, Milvus).
- **Similarity / semantic search** — embed the query with the same model, then find the closest stored vectors.
- **Cosine similarity** — checks same direction; near 1 means very similar.
- **Brute-force search** — compare against every vector; exact but too slow at scale.
- **HNSW** — index linking each vector to its neighbors.
- **ANN (Approximate Nearest Neighbor)** — fast search that usually, not always, finds the true closest.

## How It Works

### Relational database
- Products table (id, name, category, price): `SELECT * FROM products WHERE category = 'Shoes' AND price < 60;` returns Red running shoes (exact conditions).
- Strong at: exact matches (order 1001), filters and ranges, joins (orders with users), transactions (all-or-nothing, such as a money transfer).

### Where it fails
- Search "comfortable shoes for jogging" with `name LIKE '%jogging%'` returns nothing, because the product is "Red running shoes".
- It matches words, not meaning. It cannot tell jogging from running, or that two sneaker photos look alike.

### Vectors and embeddings
- 2-number example: "Red running shoes" `[0.90, 0.80]`, "comfortable jogging shoes" `[0.88, 0.82]`, "Blue cotton T-shirt" `[0.10, 0.30]`. Running and jogging are close; the T-shirt is far.
- Real vectors have hundreds or thousands of numbers (768, 1536).

### Vector database search flow
1. Embed the query text with the same embedding model.
2. The vector database finds the closest stored vectors.
3. Return their records (for example 1. Red running shoes, 2. Black leather boots).
- Code: `vector_db.search(collection="products", vector=query_vector, limit=2, filter={"price": {"lt": 100}})`. Function names vary by database. The metadata filter keeps products under 100 dollars. Each result has a `score` (higher is more similar), for example 0.93 and 0.71.
- Uses: semantic search, RAG (retrieve documents for an LLM), recommendations, image search.

### Searching fast
- With 10 million vectors, brute force gives the exact answer but is too slow.
- A vector database builds an index. HNSW connects each vector to its nearby ones; search starts at an entry point and keeps jumping to the neighbor closer to the query until none is closer. This is ANN search.
- ANN is approximate: it finds the closest most of the time, but not every time, and is much faster. The trade-off suits most use cases.
- A relational B-tree index handles exact matches and sorted ranges (`price < 60`), not "closest vector".

### Same problem, both ways (50,000 help articles)
- Question: "How do I send back shoes that do not fit?" Article: "Return and exchange policy".
- Relational: word search misses it ("send back", "fit" not present). Pros: exact, reliable, good for structured data. Con: no meaning.
- Vector: question and article embeddings are close, so it is found. Pro: finds by meaning. Cons: approximate, poor at exact lookups ("find order 1001"), no transactions or joins.

### Comparison
| Point | Relational | Vector |
|---|---|---|
| Stores | Rows and columns | Vectors with metadata |
| Finds by | Exact match, filters, ranges | Similarity of meaning |
| Query | SQL | Vector search plus filters |
| Result | Exact matching rows | Closest items, ranked by score |
| Index | B-tree etc. | HNSW and other ANN |
| Accuracy | Exact | Approximate, very close |
| Joins | Yes | Usually not |
| Transactions | Strong | Limited |
| Best for | Orders, users, payments, inventory | Semantic search, RAG, recommendations |
| Examples | PostgreSQL, MySQL | Qdrant, Milvus |

## Diagram(s)

### Semantic search flow
```mermaid
flowchart TD
    A["Search text"] --> B["Embedding model"]
    B --> C["Query vector"]
    C --> D["Vector database<br/>ANN index (HNSW)"]
    D --> E["Closest records<br/>ranked by score"]
```

### Which database to use
```mermaid
flowchart TD
    Q{"What do we need?"}
    Q -->|"exact answers, joins,<br/>transactions"| R["Relational database"]
    Q -->|"search by meaning,<br/>unstructured data"| V["Vector database"]
    Q -->|"both"| B["Use both together<br/>or pgvector in PostgreSQL"]
```

## Trade-offs & Pitfalls
- Relational: misses same-meaning-different-words queries.
- Vector: approximate results, weak for exact lookups, no real joins or transactions.
- Use the same embedding model for data and queries.

## When to use which
- **Relational**: structured data (users, orders, payments), exact answers ("balance of account 42"), joins and transactions.
- **Vector**: search by meaning, RAG, semantic search, recommendations, unstructured data (text, images, audio).
- **Both**: the relational database holds orders, users, and payments; the vector database holds embeddings for search. Alternatively, the **pgvector** extension adds vector storage and similarity search to PostgreSQL, good when vectors are not too many and we want everything in one place.

## FAQ
- Vector search in PostgreSQL? Yes, via pgvector.
- Both together? Yes, usually.
- Always the exact closest match? No, ANN is approximate.
- Filter by price or category? Yes, most support metadata filters.

## Key Takeaways
- Relational databases match exactly (words, ranges); vector databases match by meaning.
- Embeddings place similar meaning close together, and the vector database finds the nearest ones.
- Brute force is exact but slow; HNSW-based ANN is fast but approximate.
- B-tree indexes cannot answer nearest-vector queries.
- Vector databases lack strong joins and transactions, so keep structured data in a relational database.
- Most real systems combine both, or use pgvector for small scale.
