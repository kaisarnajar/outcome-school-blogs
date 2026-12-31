# How does Self-Consistency Prompting work?

> **Step 8: Prompt Engineering and Context Engineering** · ⏱️ 14 min read · [Read original](https://outcomeschool.com/blog/self-consistency-prompting)

## TL;DR
Self-Consistency Prompting asks an LLM to solve the same problem many times with step-by-step reasoning (Chain-of-Thought) at temperature above 0, then picks the final answer that appears most often. Like a vote among many attempts, it makes answers more reliable with no extra training, at the cost of more LLM calls.

## Key Concepts
- **Chain-of-Thought (CoT)** — ask the LLM to write its thinking step by step before the final answer; helps on multi-step problems.
- **Reasoning path** — one complete way of thinking from question to answer.
- **Token / probability** — the LLM writes one token at a time; each candidate next token has a probability (e.g. after "The sky is": blue 70%, clear 20%, dark 10%).
- **Greedy decoding** — always pick the top token; same question gives same answer every time.
- **Sampling** — pick randomly by probabilities.
- **Temperature** — controls sampling randomness. Low (near 0): almost always top token, similar answers. Higher (0.7 or 1.0): less likely tokens picked more, varied answers.
- **Self-Consistency** — sample many CoT paths, majority-vote the final answers. Introduced in 2022 by Google Research ("Self-Consistency Improves Chain of Thought Reasoning in Language Models"); on GSM8K (school-level math word problems) the paper reports +17.9 percentage points accuracy over a single CoT answer.
- **Few-shot CoT** — include a few solved step-by-step examples in the prompt.

## How It Works

### The problem with a single answer
LLMs can slip on multi-step problems. Example: a shop has 15 apples, sells 6, then buys 4 boxes of 3 apples. Correct: 15 - 6 = 9; 4 x 3 = 12; 9 + 12 = 21. The LLM may add 4 instead of 12 and say 13. Asked once, we get one answer and cannot tell if it is right. Goal: more reliability without retraining.

### Analogy
Ask 10 friends to solve a tricky problem independently: 7 say 21, 2 say 13, 1 says 25. Trust 21: it is unlikely so many made mistakes and landed on the same wrong number. Self-consistency does this with the same LLM thinking a little differently each time.

### Three steps
1. **Prompt with CoT** (optionally few-shot CoT).
2. **Sample many reasoning paths**: send the same prompt many times (say 10) with temperature above 0; each reply follows a slightly different path, some right, some with small mistakes.
3. **Majority vote on final answers**: ignore the reasoning text, count each final answer, pick the most voted.

Note: vote is on the final answer only, not the steps; different steps reaching the same answer all count as votes for it.

### Worked example (5 paths, temperature 0.7)
| Path | Reasoning | Answer |
|---|---|---|
| 1 | 15 - 6 = 9; 4 x 3 = 12; 9 + 12 | 21 |
| 2 | new apples 12; 15 + 12 = 27; 27 - 6 | 21 |
| 3 | 15 - 6 = 9; adds 4 boxes as 4 apples: 9 + 4 | 13 (wrong) |
| 4 | 9 left; 12 new; 9 + 12 | 21 |
| 5 | 15 + 12 = 27; minus 6 | 21 |

Votes: 21 = 4, 13 = 1, so the answer is 21. Path 3 erred (added 4 boxes as 4 apples); a single ask could have returned it. Paths 2 and 5 used a different step order but reached the same answer.

### Why voting works
- Many routes lead to the one right answer, but wrong answers are scattered: a mistake can occur at many places (wrong add, wrong multiply, misread question), each yielding a different wrong answer (13, 25, 30), so wrong votes split.
- Correct paths all land on 21 and collect votes together.
- Caveat: works only if the correct answer is more frequent than any single wrong answer. If the LLM repeats the same mistake on most paths, the vote picks the wrong answer.

### Code (Python)
```python
from collections import Counter

def extract_answer(reply):
    return reply.split("The answer is")[-1].strip(" .")

def self_consistency(question, num_paths=10):
    prompt = question + "\nLet's think step by step. End with 'The answer is X.'"
    answers = []
    for _ in range(num_paths):
        reply = ask_llm(prompt, temperature=0.7)
        answers.append(extract_answer(reply))
    votes = Counter(answers)
    best_answer, count = votes.most_common(1)[0]
    return best_answer
```
- `ask_llm` calls the LLM with given temperature; `extract_answer` pulls only the final answer (hence the fixed "The answer is X." format); `Counter` counts; `most_common(1)` gives the top answer. ["21","21","13","21","21"] returns "21".
- Note: force a fixed format and clean answers; "21" and "21 apples" would be counted as different.

### How many answers to sample?
- 1 path = normal CoT, no vote. 5 paths = good gain for small cost. 10 to 40 paths = better, but cost grows.
- In the paper, accuracy kept rising with more paths, gains shrinking after a point; results up to 40 paths.
- 10 paths means about 10x cost and longer wait (unless requests sent in parallel). Choose by importance of correctness vs affordable cost and time.
- Spending more compute at answer time for a better answer is also a key idea behind reasoning models (see the Large Reasoning Models blog).

## Diagram(s)

### Self-consistency flow
```mermaid
flowchart TD
    Q["Question + think step by step<br/>temperature above 0"] --> P1["Path 1"]
    Q --> P2["Path 2"]
    Q --> P3["Path 3"]
    Q --> P4["Path 4"]
    P1 --> A1["21"]
    P2 --> A2["21"]
    P3 --> A3["13"]
    P4 --> A4["21"]
    A1 --> V["Majority vote<br/>21 = 3 votes, 13 = 1 vote"]
    A2 --> V
    A3 --> V
    A4 --> V
    V --> F["Final answer: 21"]
```

## Trade-offs & Pitfalls
Advantages:
- Improves accuracy on reasoning tasks (math, logic puzzles, common-sense).
- No extra training; works with any LLM that supports sampling.
- Easy to add on top of CoT.
- Vote count is a confidence signal: 9 of 10 is far more trustworthy than 4 of 10.

Disadvantages:
- More cost (many calls per question) and slower, unless parallel.
- Needs a clear final answer to vote on (number, letter, short word); poor for open-ended tasks like essays.
- If the LLM has a strong wrong belief, most paths repeat the mistake and voting does not help.

### Greedy CoT vs Self-Consistency
| Point | Greedy CoT | Self-Consistency |
|---|---|---|
| LLM calls | 1 | Many (5 to 40) |
| Temperature | 0 or very low | Above 0 (e.g. 0.7) |
| Reasoning paths | One | Many different |
| Final answer | The only answer | Majority vote |
| Accuracy on reasoning | Good | Better |
| Cost and time | Low | Higher |
| Confidence signal | None | Vote count |
| Best for | Quick, cheap answers | Important questions with a clear final answer |

Self-consistency trades cost for reliability. To have the LLM judge each step and backtrack instead of only voting, see Tree of Thoughts.

### FAQ
- Needs extra training? → No; only changes how we ask and pick the answer.
- Works at temperature 0? → No; greedy decoding gives identical answers, so votes are all the same. Need above 0 (e.g. 0.7).
- Works for open-ended tasks like essays? → Not well; no clear answer to count.
- Can it still be wrong? → Yes, if the same mistake dominates the paths.

## Key Takeaways
- Self-consistency = CoT + sampling many paths + majority vote on final answers.
- It needs temperature above 0; at 0 every path is identical.
- Wrong answers scatter while correct paths converge, so the right answer usually wins the vote.
- Vote only the final answer, in a fixed extractable format, and normalize before counting.
- No training needed, but cost and latency scale with the number of paths (5 to 40 typical).
- Vote count doubles as a confidence signal.
- Fails on open-ended outputs and when the model consistently holds the same wrong belief.
- Reported by Google Research (2022): +17.9 points on GSM8K over single CoT.
