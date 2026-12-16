# How do you evaluate a RAG system?

> **Step 13: Evaluation and Observability** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/rag-evaluation)

## TL;DR
Evaluate a RAG system by testing its two parts separately on a fixed test set: did the retriever find the right chunks (Hit Rate, Recall@K, Precision@K, MRR), and did the LLM write a correct answer from them (Faithfulness, Answer Relevance, Answer Correctness)? An LLM-as-a-judge automates grading. Reading the numbers tells you which part to fix, then you change one thing and re-run the same test set.

## Key Concepts
- **Evaluation** — measuring quality with numbers on a fixed question set so versions can be compared.
- **Chunks** — small pieces of documents; the retriever finds useful ones, the LLM answers from them.
- **Test set / golden dataset** — fixed questions, each with ground truth answer and correct chunk ids.
- **Ground truth** — the answer we know is true.
- **Hallucination** — LLM confidently states something untrue or not in the given text.
- **LLM-as-a-judge** — a strong LLM grades outputs with clear instructions.
- **RAG Triad** — Context Relevance, Groundedness, Answer Relevance (named by TruLens).

## How It Works
### Why evaluate
Hand-testing five questions hides failures (example: HR bot says all unused leave carries forward; real policy is 10 days). Without evaluation we do not know how good the system is, whether a change (chunk size, prompt) helped, or which part caused a wrong answer.

### Two parts, two failures
Flow: Question to Retriever (over chunked docs) to top chunks to LLM to Answer.
- **Failure 1**: retriever brings wrong pages; LLM never sees the right info.
- **Failure 2**: retriever is right, but the LLM ignores, misreads, or adds things.

Open-book exam analogy: wrong page opened vs right page but wrong answer. Fixes differ, so evaluate retrieval and generation separately, plus end to end.

### Building a test set
Row: Question, Correct answer (ground truth), Correct chunks (ids). Ways to build:
- Write by hand: best quality, slow.
- Real user questions from logs, experts write answers.
- LLM-generated from a chunk: fast, but review them; often too easy.

Start with 50 to 200 good questions. Include tricky ones: need two chunks, numbers and dates, and not-in-documents questions (correct behavior: "I do not know"). Those have no correct chunks, so skip retrieval metrics and check only the final answer.

### Retrieval metrics
Retrieve top K (e.g. 5). Example: correct chunks = chunk_42, chunk_43; retrieved ranks 1-5 = chunk_10, chunk_42, chunk_7, chunk_88, chunk_15.

| Metric | Meaning | Example | Tells us |
|---|---|---|---|
| Hit Rate | At least one correct chunk in top K (1 or 0, averaged) | 1 | 0.9 means 90% of questions got at least one |
| Recall@K | Found correct / all correct | 1/2 = 0.5 | Low means info is missing for the LLM |
| Precision@K | Correct in top K / K | 1/5 = 0.2 | Low means noise: cost and confusion |
| MRR | Average of 1 / rank of first correct chunk | rank 2 gives 0.5 (rank 1 gives 1, rank 5 gives 0.2) | Top results get most attention |

Code `retrieval_scores(retrieved, correct, k=5)` returns `(1, 0.5, 0.2, 0.5)`; average over questions; average of rr is MRR. Without correct-chunk labels, have an LLM judge each chunk's relevance (Context Relevance / Context Precision). See the Precision vs Recall trade-off.

### Generation metrics
- **Faithfulness (Groundedness)** — supported claims / total claims; catches hallucination. Chunk: "carry forward up to 10 days"; answer adds "extra days paid out in cash": claim 1 supported, claim 2 not, so 1/2 = 0.5. Unsourced claims count even if true.
- **Answer Relevance** — does the answer address the question? A faithful but off-topic answer (policy updated in 2022) scores low.
- **Answer Correctness** — answer vs ground truth. A perfectly faithful answer to a wrong chunk is still incorrect, so both are needed.

| Metric | Compares | Catches |
|---|---|---|
| Faithfulness | Answer vs retrieved chunks | Made-up facts |
| Answer Relevance | Answer vs question | Off-topic or vague |
| Answer Correctness | Answer vs ground truth | Wrong final answers |

### LLM-as-a-judge
Manual checking of thousands of answers is slow and costly. For Faithfulness, the judge prompt gives context and answer, asks to split the answer into claims and label each SUPPORTED or NOT SUPPORTED; our code counts labels and computes the score. RAGAS and TruLens ship ready-made judge prompts. The judge can err, so:
- Check it against human grades on about 50 answers.
- Use simple labels, not a 1 to 10 score.
- Ask for a short reason.
- Use a strong model and keep the judge prompt fixed when comparing versions.

### RAG Triad
- **Context Relevance** — retrieved chunks relevant to question (checks retriever).
- **Groundedness** — answer supported by chunks (= Faithfulness).
- **Answer Relevance** — answer addresses question.

If all three are strong, the answer is on topic and not made up.

### Other things to measure
Latency (seconds), cost per question (mainly LLM), refusal behavior (says "I do not know" instead of inventing), user feedback (thumbs up/down; badly rated questions go back into the test set).

### Worked example
1. Build a 100-question test set with answers and chunks.
2. Run and record: Recall@5 0.62, MRR 0.48, Faithfulness 0.91, Answer Correctness 0.58.
3. Read: high Faithfulness means LLM sticks to chunks; low Recall@5 means 38% of correct chunks missed; low correctness is mainly a retrieval problem.
4. Fix the weak part: better chunk size, add keyword search alongside semantic search, or add a reranker (reorders found chunks more carefully).
5. Re-run the same set: Recall@5 0.85 and Answer Correctness 0.79 means keep the change.

Change one thing at a time.

## Diagram(s)
### Where RAG fails and what to measure
```mermaid
flowchart TD
    Q["Question"] --> R["Retriever"]
    R --> C["Top K chunks"]
    C --> L["LLM"]
    L --> A["Answer"]
    R -.->|"Hit Rate, Recall@K, Precision@K, MRR, Context Relevance"| M1["Retrieval evaluation"]
    L -.->|"Faithfulness, Answer Relevance, Answer Correctness"| M2["Generation evaluation"]
```

### Improvement loop
```mermaid
flowchart LR
    T["Build test set"] --> S["Run and score"]
    S --> D["Diagnose: retrieval or generation?"]
    D --> F["Fix one thing"]
    F --> S2["Re-run same test set"]
    S2 --> K{"Better?"}
    K -->|"yes"| Keep["Keep change"]
    K -->|"no"| D
```

## Trade-offs & Pitfalls
- Generated test questions are often too easy; review them.
- Recall@K, Precision@K, MRR need correct-chunk labels; otherwise use LLM-judged Context Relevance.
- Judges make mistakes; validate against humans and fix the judge prompt.
- Faithfulness alone is not enough: faithful to a wrong chunk is still wrong.
- Quality is not the only metric; latency and cost matter.

## FAQ
- How many test questions? → 50 to 200 to start, including tricky and unanswerable ones.
- Retrieval eval without labels? → Yes, LLM-judged Context Relevance or Precision.
- Faithfulness vs Answer Correctness? → Chunks vs ground truth; need both.
- Retrieval or generation fault? → High Faithfulness with low Recall@K means retrieval.
- Answer not in documents? → Should say "I do not know"; test it, skip retrieval metrics.

## Key Takeaways
- Evaluate retrieval and generation separately, then end to end.
- Build a fixed golden test set (50 to 200 questions) with ground truth and correct chunks.
- Retrieval: Hit Rate, Recall@K (missing info), Precision@K (noise), MRR (rank of first hit).
- Generation: Faithfulness (supported claims / total), Answer Relevance, Answer Correctness.
- LLM-as-a-judge scales grading; validate against humans, use simple labels and reasons.
- The RAG Triad: Context Relevance, Groundedness, Answer Relevance.
- Also track latency, cost, refusal behavior, user feedback.
- Change one thing at a time and re-run the same test set.
