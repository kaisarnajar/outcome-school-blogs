# RAG vs Fine-Tuning

> **Step 7: Training, Fine-Tuning, and Alignment** · ⏱️ 13 min read · [Read original](https://outcomeschool.com/blog/rag-vs-fine-tuning)

## TL;DR
RAG hands an LLM relevant information from our documents at question time; Fine-Tuning changes the model itself with our examples. Use RAG when the model does not know something (changing knowledge), Fine-Tuning when it does not behave as wanted (style, format). They can be combined.

## Key Concepts
- **Frozen knowledge** — an LLM knows nothing after its training cutoff and nothing about our private data; it may hallucinate an answer.
- **RAG (Retrieval-Augmented Generation)** — Retrieval (find pieces), Augmented (add to the prompt), Generation (LLM answers). The LLM is unchanged; only its input changes.
- **Chunk / embedding / vector database** — document pieces; number lists capturing meaning; a database for fast similar-embedding search.
- **Fine-Tuning** — further training of a trained LLM on our examples, updating its parameters and giving a new model version.
- **LoRA** — keep original parameters frozen and train a small number of extra ones; cheaper.
- **Catastrophic forgetting** — over-training on a narrow task worsens earlier skills.
- Analogy: RAG is an open-book exam; Fine-Tuning is a training course with no book at exam time.

## How It Works

### The problem
Example: a support assistant asked "What is the refund period for the Pro plan?" has never seen our policy, so it says it does not know or hallucinates. Sometimes the issue is behavior (company tone, fixed format, short answers). Try better prompts first; if not enough, RAG or Fine-Tuning.

### How RAG works
**Prepare once:**
1. Take documents (policy, manual, FAQ).
2. Split into chunks (e.g. paragraphs), since a full manual is too long to send each time.
3. Convert each chunk to an embedding.
4. Store chunks and embeddings in a vector database.

**Per question:**
1. User asks the question.
2. Embed the question.
3. Search the vector database for the closest chunks (top_k, e.g. 3). Top: "Pro plan customers can ask for a full refund within 30 days of purchase."
4. Build a prompt with chunks and question ("Answer using only the context below; if not there, say I do not know").
5. LLM answers: full refund within 30 days.

```python
question_embedding = embed(question)
chunks = vector_db.search(question_embedding, top_k=3)
prompt = build_prompt(chunks, question)
answer = llm.generate(prompt)
```

If the policy changes from 30 to 45 days, update the document and re-create chunks and embeddings; no training.

### How Fine-Tuning works
Goal example: replies that are polite, short, ending with "Reply here if you need more help."
1. Collect hundreds or thousands of input/output examples (e.g. input "My payment failed twice." with the ideal reply).
2. Start from an already trained LLM.
3. Show examples repeatedly; compare output to the ideal and nudge parameters.
4. Get a fine-tuned model; test on unseen questions.
5. Use it in the app. It now replies in our style with no special prompt instructions.

Limits:
- Poor for facts that change often (retrain on policy change).
- Can still mix up facts and hallucinate because it looks nothing up.
- Catastrophic forgetting.

### RAG vs Fine-Tuning

| Feature | RAG | Fine-Tuning |
|---|---|---|
| Changes | The input to the model | The model itself |
| Best for | Adding knowledge | Behavior, style, format |
| New information | Update documents, no training | Collect data and retrain |
| Upfront cost | Lower (search plus database) | Higher (data prep, training) |
| Cost per question | Higher (longer prompts) | Lower (shorter prompts) |
| Shows sources | Yes | No |
| Hallucination | Lower, answers from documents | Can still occur for facts |
| Data needed | Our documents | Hundreds or thousands of examples |
| Main risk | Wrong chunks retrieved | Outdated facts, forgetting |

### When to use which
- **RAG:** answers depend on our documents; information changes often; sources needed; per-user access control over documents.
- **Fine-Tuning:** fixed style, tone or format; better at a specific task (e.g. ticket classification); smaller cheaper model doing one task nearly as well as a bigger one; long instruction-heavy prompts the model should absorb.
- Rule: "model does not know" means RAG; "does not behave as wanted" means Fine-Tuning. Start with good prompts and RAG (cheaper, faster), move to Fine-Tuning only if insufficient.

### Together
Fine-tune for tone, format and careful use of given context; use RAG to supply the latest policies for each question.

## Diagram(s)

### RAG answering flow
```mermaid
flowchart TD
    A["User question"] --> B["Embed question"]
    B --> C["Search vector database"]
    C --> D["Closest chunks"]
    D --> E["Build prompt: chunks + question"]
    E --> F["LLM writes answer"]
```

### Fine-Tuning flow
```mermaid
flowchart TD
    A["Already trained LLM"] --> B["Train on our examples"]
    B --> C["Parameters updated"]
    C --> D["New fine-tuned model"]
```

## Trade-offs & Pitfalls
- RAG: longer prompts mean more cost and latency; wrong retrieval means wrong answer.
- Fine-Tuning: costly data and training, stale facts, forgetting, still hallucinates.
- Fine-Tuning does not stop hallucination; RAG lowers it and can cite the source.

## Key Takeaways
- RAG changes what the model sees; Fine-Tuning changes the model.
- RAG for fresh or private knowledge; Fine-Tuning for style, format and task skill.
- RAG updates need no training; Fine-Tuning needs new data and retraining.
- RAG costs less upfront but more per query; Fine-Tuning the reverse.
- Only RAG can show sources.
- Start with prompts, then RAG, then Fine-Tuning; combining both is common.
