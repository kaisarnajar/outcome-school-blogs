# Embeddings vs Vectors

> **Step 3: Generative AI and the Transformer Architecture** · ⏱️ 11 min read · [Read original](https://outcomeschool.com/blog/embeddings-vs-vectors)

## TL;DR
A vector is any ordered list of numbers and need not carry meaning. An embedding is a vector created by a trained model so that similar things get vectors close together. Every embedding is a vector, but not every vector is an embedding. In AI, people say "vector" to mean embedding.

## Key Concepts
- **Vector** — ordered list of numbers; each number is a dimension; position matters (change order, change meaning).
- **One-hot encoding** — vector with 1 at the word's own position and 0 elsewhere.
- **Embedding** — vector from a trained model representing data (word, sentence, image, audio) so that similar meaning means close vectors.
- **Embedding model** — model taking data in and giving a vector out.
- **Cosine similarity** — checks whether two vectors point the same way; range -1 to 1.

## How It Works

### What is a vector?
- Examples: house `[3, 1200, 10]` (bedrooms, sq ft, age); color `[255, 0, 0]` (RGB, pure red); map point `[28.61, 77.21]` (lat/long of New Delhi).
- A human decided each position's meaning, and each number is readable.
- Used in math, physics, graphics, ML. It is just a container of numbers and says nothing about their origin.

### Why a plain vector is not enough
- One-hot for 4 words: cat `[1,0,0,0]`, dog `[0,1,0,0]`, car `[0,0,1,0]`, bus `[0,0,0,1]`.
- Every word is equally far from every other: cat is as far from dog as from bus, so no meaning is captured.
- Real vocabularies exceed 100,000 words, so each vector has 100,000+ numbers, all 0 but one, which wastes memory.

### What is an embedding?
- Same words in 2D: cat `[0.81, 0.92]`, dog `[0.78, 0.88]`, car `[0.12, 0.25]`, bus `[0.15, 0.21]`. Cat and dog are close, car and bus are close, and animals are far from vehicles. It is a "map of meaning".
- Differences from a plain vector:
  - **Learned**, not hand-made.
  - **Captures meaning**: distance shows similarity.
  - **Dense**: almost all numbers non-zero and useful.
  - **Smaller**: typically 384, 768, 1536 numbers, not 100,000.
  - **Not readable**: meaning is spread across all numbers, so no single number means "animal".

### How is it created?
- An embedding model maps data to a vector, for example "I love my dog" to 384 numbers.
- For text, the model learns from huge text that words in similar contexts have similar meanings (cat and dog appear near "pet", "feed", "vet"). Word2Vec is the detailed example.
- Code: `SentenceTransformer("all-MiniLM-L6-v2")`, then `model.encode(sentences)`. For 3 sentences, `embeddings.shape` gives `(3, 384)`.
- **Caveat:** embeddings from different models cannot be compared, because each model has its own map. Use the same model for all data to compare.

### Comparing embeddings
- Cosine similarity: near 1 means very similar, near 0 means unrelated, and the range is -1 to 1.
- `util.cos_sim`: "I love my dog" vs "I adore my puppy" gives about 0.71, despite almost no shared words. Vs "The stock market fell today" it gives about 0.02.
- Uses: semantic search (by meaning), RAG (retrieve pieces for an LLM), recommendations, clustering (such as support tickets by topic).

### Embeddings vs Vectors
| Point | Vector | Embedding |
|---|---|---|
| What | Any ordered list of numbers | Vector representing data meaning |
| Who makes it | Anyone: human, formula, model | Trained embedding model |
| Numbers | Often clear (bedrooms, price) | Not readable one by one |
| Captures meaning | Not necessarily | Yes, similar items close |
| Example | `[255, 0, 0]` red | 384 numbers for "I love my dog" |
| Used in | Math, physics, graphics, any data | Search, RAG, recommendations, clustering |

"Vector" describes the form (list of numbers); "embedding" describes the job (represent meaning).

### Why people mix the words
- In AI, "store the vectors in a vector database" means embeddings, because almost all vectors stored and searched are embeddings.
- "Vector embedding" means the same as embedding.
- In math, physics, or graphics, a vector is any list of numbers.

## Diagram(s)

### From data to comparison
```mermaid
flowchart LR
    A["Text, image or audio"] --> B["Embedding model"]
    B --> C["Embedding vector<br/>(for example 384 numbers)"]
    C --> D["Cosine similarity"]
    D --> E["Search, RAG,<br/>recommendations, clustering"]
```

### Vector vs embedding
```mermaid
flowchart TD
    V["Vector: any ordered list of numbers"]
    V --> H["Hand-made or formula<br/>house, color, one-hot"]
    V --> E["Embedding: made by a trained model<br/>captures meaning, dense, small"]
```

## Trade-offs & Pitfalls
- One-hot vectors are valid but carry no meaning, and are huge and sparse.
- Individual embedding numbers are not interpretable.
- Never mix embeddings from different models.

## Key Takeaways
- A vector is just an ordered list of numbers, and meaning is optional.
- An embedding is a vector from a trained model where similar meaning means close vectors.
- Every embedding is a vector, but not every vector is an embedding.
- One-hot vectors are equidistant, long, and sparse; embeddings are dense, learned, and a few hundred to a few thousand numbers.
- Compare embeddings with cosine similarity (-1 to 1), and only within the same model.
- In LLM, RAG, and vector database contexts, "vector" almost always means embedding.
