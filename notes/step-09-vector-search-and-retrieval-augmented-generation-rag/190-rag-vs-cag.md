# RAG vs CAG

> **Step 9: Vector Search and RAG** · ⏱️ 12 min read · [Read original](https://outcomeschool.com/blog/rag-vs-cag)

## TL;DR
RAG searches the documents for every question and adds only the relevant chunks to the prompt. CAG loads all documents into the LLM once, saves the processed KV Cache, and reuses it for every question with no search. RAG works for knowledge of any size; CAG works only when the knowledge fits in the context window.

## Key Concepts
- **RAG (Retrieval-Augmented Generation)** — Retrieval (find relevant pieces) + Augmented (add to prompt) + Generation (LLM answers from them).
- **Embedding** — list of numbers representing the meaning of text; similar meaning gives similar numbers. A vector database stores them and finds those closest to a question.
- **Token** — small piece of text (a word or part of a word).
- **Prefill** — first pass over the full prompt, where the LLM computes Keys and Values for every token.
- **KV Cache** — memory where the LLM saves Keys and Values so it does not recompute them. Reusable for a new prompt only if the start of the prompt is exactly the same.
- **CAG (Cache-Augmented Generation)** — load all knowledge into context once, save the KV Cache, reuse it for every question, no retrieval. Introduced in a research paper in December 2024; practical because of large context windows (many LLMs read more than 100,000 tokens).
- **Prompt caching** — LLM providers save the KV Cache of a repeated prompt start for us; engines like vLLM also reuse it. Similar benefit to CAG without writing it ourselves.

## How It Works
### The problem both solve
An LLM knows only its training data, not our HR policy or manuals. Example: an HR assistant answering "How many sick leaves do I get?" or "Can I carry forward unused leaves?". Documents must reach the LLM either by finding relevant parts per question (RAG) or by giving everything once and reusing the work (CAG).

### RAG
1. **Indexing** (once, and again on changes): documents, split into chunks, embedding model, one embedding per chunk, vector database.
2. **Answering** (each question): embed question, vector DB returns top 3 chunks, prompt = chunks + question, LLM writes answer.

```python
def answer_with_rag(question):
    question_embedding = embed(question)
    chunks = vector_db.search(question_embedding, top_k=3)
    prompt = f"Answer using only this information:\n{chunks}\n\nQuestion: {question}"
    return llm.generate(prompt)
```

- **Advantage:** works for any amount of data (millions of documents) since the LLM sees only a few chunks.
- **Disadvantage:** every question needs a search (extra time); wrong chunks give a wrong answer even if the right one exists; must build and maintain chunking, embedding model, and vector database.

### KV Cache
For a 30,000-token HR prompt, prefill takes time. If the next question starts with the same 30,000 tokens, the saved Keys and Values are reused and only the new question is processed. This is the idea CAG builds on.

### CAG
1. **Preloading** (once, and again on changes): all HR documents at the start of the prompt, run prefill once, save KV Cache.
2. **Answering** (each question): saved cache + question, LLM processes only question tokens, writes answer.

```python
docs_cache = llm.prefill(load_all_documents())   # once
def answer_with_cag(question):
    return llm.generate(question, kv_cache=docs_cache)
```

- No embedding, chunking, vector database, or search; the LLM sees all documents every time.
- The question adds a few tokens to the cache; in real systems these are removed after each answer so the next question starts from the clean documents-only cache.
- **Advantage:** no retrieval, so no missed chunk; the LLM can connect facts spread across documents; fast (documents already processed); fewer parts.
- **Disadvantage:** knowledge must fit the context window; long-prompt KV Cache uses a lot of GPU memory; any document change means rebuilding the cache; very long prompts can make the LLM miss details in the middle.

### Same assistant, both ways
HR documents: 40 pages, about 30,000 tokens. Question: "Can I carry forward my unused sick leaves?"
- **RAG:** top 3 chunks are about "sick leave count" and "leave application process"; the chunk "Unused sick leaves cannot be carried forward" (page 31) was not retrieved, so the answer is incomplete.
- **CAG:** the cache of all 40 pages is ready; the LLM sees page 31 and answers "No". CAG wins because knowledge is small.
- If knowledge grows to 20,000 pages (about 15 million tokens), it fits no context window, so CAG cannot work; RAG still works. RAG wins.

### RAG vs CAG
| Point | RAG | CAG |
|---|---|---|
| Main idea | Search, add only relevant chunks | Load all knowledge once, reuse KV Cache |
| Retrieval step | Yes, every question | No |
| Knowledge size | Any, even millions of documents | Must fit context window |
| Main parts | Chunking, embedding model, vector DB | Long-context LLM and KV Cache |
| Speed per question | Search time plus short prompt | No search, documents pre-processed |
| Main risk | Search misses right chunk | Too large, or details lost in long text |
| Documents change | Re-index only changed ones | Rebuild whole cache |
| Memory | Small prompts, less GPU memory | Large KV Cache, more GPU memory |

### When to use which
- **RAG:** large knowledge (thousands of documents), frequently changing documents, need to show the exact source of each answer.
- **CAG:** small knowledge that fits the context (product manual, policy, small FAQ), rarely changing, want a simple system with no vector DB, questions need facts from many parts at once.
- **Combine:** keep small, most-used knowledge in the KV Cache (CAG) and use RAG for large, rarely used knowledge.

### FAQ
- Is CAG the same as prompt caching? Not exactly, but built on the same idea.
- Does CAG need a vector database? No; fewer parts than RAG.
- Documents change in CAG? Whole cache is rebuilt (prefill on everything again); RAG re-indexes only changed documents.
- Can both be used together? Yes, as above.

## Diagram(s)
### RAG vs CAG flow
```mermaid
flowchart TD
    Q["Employee question"]
    subgraph RAG["RAG"]
        E["Embed question"] --> V["Vector DB: top 3 chunks"] --> P["Prompt = chunks + question"] --> L1["LLM answers"]
    end
    subgraph CAG["CAG"]
        C["Saved KV Cache of all documents"] --> A["Add question"] --> L2["LLM processes only question tokens and answers"]
    end
    Q --> E
    Q --> A
```

## Trade-offs & Pitfalls
- RAG: retrieval errors cause wrong answers; extra latency; more components to maintain.
- CAG: context-window limit, high GPU memory, full cache rebuild on change, details in the middle of long prompts may be missed.

## Key Takeaways
- RAG retrieves relevant chunks per question; CAG preloads all knowledge and reuses the KV Cache.
- The KV Cache stores Keys and Values from prefill and is reusable only when the prompt start is identical.
- CAG needs no embedding, chunking, vector DB, or search, but knowledge must fit the context window.
- RAG scales to millions of documents and re-indexes only changed ones; CAG rebuilds the whole cache.
- CAG can connect facts across documents and avoids missed-chunk errors; RAG saves GPU memory.
- Prompt caching from providers or vLLM gives a CAG-like benefit.
- Hybrid: CAG for small hot knowledge, RAG for large cold knowledge.
