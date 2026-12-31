# What is Test-Time Compute? How LLMs Think Longer to Get Better Answers

> **Step 6: Types of Language Models** · ⏱️ 15 min read · [Read original](https://outcomeschool.com/blog/test-time-compute)

## TL;DR
Test-Time Compute is the extra computing work an LLM does while answering, so it can think longer and answer better. The model's parameters stay unchanged; we spend more effort per question via step-by-step reasoning, voting, judge-based selection, or self-refinement. It helps on hard reasoning but costs more, is slower, and has diminishing returns.

## Key Concepts
- **Training time** — model learns from trillions of tokens, weeks or months, costly. **Test (inference) time** — model answers each question. Analogy: year of study vs three hours in the exam hall.
- **Compute** — amount of computing work (calculations, time, cost).
- **Test-Time Compute (scaling)** — compute spent while answering; scaling = giving more to hard questions.
- **Chain of Thought (CoT)** — write reasoning before the answer ("Let's think step by step").
- **Self-Consistency / Majority Voting** — sample many answers, pick the most common.
- **Best-of-N** — N answers, a verifier / reward model scores them, pick the top.
- **Process Reward Model** — verifier that scores each reasoning step.
- **Beam Search over steps** — keep only the best partial paths (see Tree of Thoughts).
- **Self-Refinement** — model reviews and improves its own answer.
- **Reasoning models** — trained (RL) to think long by themselves; **thinking budget** caps thinking tokens.

## How It Works

### The problem: fixed effort
An LLM does roughly the same work per token. "What is 2 + 2?" needs little; a multi-leg train question needs many steps. Jumping straight to the answer forces all steps silently, often wrongly. A student uses rough work for hard questions; test-time compute gives the LLM that ability.

### Way 1: Chain of Thought
Train example (3:40 PM, 210 km at 60 km/h, 25 min wait, 90 km at 45 km/h). Direct answer 7:10 PM (wrong; only first leg counted). With CoT: 3.5 h -> 7:10 PM, wait -> 7:35 PM, 2 h -> 9:35 PM (correct). Each written token feeds the next, acting as rough work. More thinking tokens = more compute.

### Way 2: Majority voting
Randomness in token choice gives different paths. 5 attempts: 9:35, 9:35, 9:10, 9:35, 7:35 -> pick 9:35 (3 of 5). Wrong answers spread out, correct paths converge. Costs 5x compute for reliability. Works for short comparable answers (numbers, choices), not essays.

### Way 3: Best-of-N with a judge
LLM generates N answers, verifier scores each (e.g. 0.21, 0.88, 0.35, 0.62 -> pick Answer 2). Step-level verifiers (Process Reward Models) let us drop bad paths early: write step 1 four ways, keep best 2, continue (beam search). For code, run tests as the judge.

### Way 4: Self-refinement
Write answer -> review for mistakes -> improved answer -> repeat. Ways 2 and 3 spend compute in parallel; Way 4 in sequence. Works best with outside signal (e.g. code error message).

| Way | How compute is spent | Judge | Best for |
|---|---|---|---|
| Chain of Thought | More tokens in one answer | No | Multi-step questions |
| Majority Voting | Many answers in parallel | No | Short answers |
| Best-of-N | Many answers in parallel | Yes | Tasks with good verifier |
| Self-Refinement | One answer, many rounds | No | Tasks with outside feedback |

### Reasoning models
Instead of external prompting, models are trained to do Way 1 + Way 4 on their own: break problem into steps, try, notice mistakes, backtrack. Training via Reinforcement Learning (RLVR):
1. Give a problem with known answer (math, code with tests).
2. Model thinks and answers.
3. Correct final answer = reward, wrong = none.
4. Update parameters so rewarded thinking becomes more likely.

The model learns that longer, careful thinking earns more reward and starts checking its work. Thinking budget: low = fast, high = slower and usually better on hard questions.

### Scaling
- Accuracy rises with more thinking or samples on hard math/coding, up to a point.
- A smaller model that thinks longer can match a much bigger model answering directly, but only if it already gets the question right at least sometimes.
- Two levers: more training compute (bigger model) or more test compute, which can be decided per question.
- Diminishing returns (majority voting illustration, problems solved of 100): 1 answer = 40, 5 = 52, 25 = 58, 100 = 59. 25 to 100 costs 4x for almost nothing.
- Limits: if the model is mostly wrong, more votes do not fix it; with a faulty verifier, more answers give more chances to pick a wrong-looking-right one.

## Diagram(s)

### Four ways to add test-time compute
```mermaid
flowchart TD
    Q["Hard question"] --> W1["Way 1: Chain of Thought<br/>more tokens in one answer"]
    Q --> W2["Way 2: Majority Voting<br/>N answers, most common wins"]
    Q --> W3["Way 3: Best-of-N<br/>verifier picks the best"]
    Q --> W4["Way 4: Self-Refinement<br/>write, review, improve"]
    W1 --> A["Better answer"]
    W2 --> A
    W3 --> A
    W4 --> A
```

### RL training of a reasoning model
```mermaid
flowchart LR
    P["Problem with known answer"] --> T["Model thinks and answers"]
    T --> C{"Final answer correct?"}
    C -->|"yes"| R["Reward"]
    C -->|"no"| N["No reward"]
    R --> U["Update parameters"]
    N --> U
    U --> P
```

## Trade-offs & Pitfalls
Advantages:
- Better answers on math, coding, planning.
- No retraining for Ways 1 to 4.
- Effort set per question.
- Smaller model plus thinking can sometimes replace a bigger one.

Disadvantages:
- Costs more (every thinking token and extra answer).
- Slower for the user.
- Little help on easy questions or missing knowledge; thinking cannot create facts never learned.
- Overthinking on simple questions.
- Best-of-N only as good as its verifier.
- Self-refinement without outside signal can turn a correct answer wrong.
- Use by use case: fast answer for simple chat, long thinking for hard math or tricky bugs.

## FAQ
- Changes parameters? → No; only work at answer time changes, no retraining.
- Same as inference time? → No; inference time is the phase, test-time compute is the work spent in it.
- Fix missing facts? → No.
- Self-refinement worse? → Models are poor at finding own mistakes without outside feedback.
- Small beats big? → Sometimes, if the small model is right at least some of the time.

## Key Takeaways
- Test-time compute = extra work during answering, with the same model weights.
- Four ways: CoT, majority voting, Best-of-N with a verifier, self-refinement.
- Voting and Best-of-N spend compute in parallel; refinement in sequence.
- Reasoning models learn long thinking via RL with verifiable rewards; thinking budget controls effort.
- Gains have diminishing returns (e.g. 25 to 100 samples barely helps).
- It trades cost and latency for accuracy; use it for hard questions only.
