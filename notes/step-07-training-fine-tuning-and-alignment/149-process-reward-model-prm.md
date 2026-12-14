# How do Process Reward Models (PRMs) work?

> **Step 7: Training, Fine-Tuning, and Alignment** · ⏱️ 15 min read · [Read original](https://outcomeschool.com/blog/process-reward-model-prm)

## TL;DR
A Process Reward Model (PRM) scores every step of an LLM's reasoning instead of only the final answer. It catches lucky-but-wrong reasoning and locates the failing step. PRMs are trained with human or automatic step labels and used for Best-of-N, step-wise beam search, and dense-reward RL.

## Key Concepts
- **Reward model** — reads an answer and outputs a score (higher = better); used to pick the best answer or as the reward in Reinforcement Learning.
- **Outcome Reward Model (ORM)** — one score for the whole solution based on the final answer.
- **Process Reward Model (PRM)** — a score per step (one line/sentence).
- **Marker token** — special token marking the end of each step, where the PRM emits its score.
- **Generative PRM** — writes a short verbal check for each step before scoring; often more accurate.
- **PRM800K** — OpenAI dataset, ~800,000 human step labels (positive/negative/neutral) on math solutions.
- **Best-of-N, Beam Search, Test-Time Compute, dense reward, reward hacking**.

## How It Works
### ORM and its problem
Question: pen costs 4 rupees, Ravi buys 4, pays 32; change is 16.
- Solution A: 4x4=16; 32-16=16. Correct reasoning.
- Solution B: 4+4=8; 8x2=16. Wrong reasoning, right answer by luck.

ORM scores: A 0.94, B 0.93. Problems: wrong reasoning gets rewarded (lucky shortcuts learned); no idea which step failed in a 10-step solution; feedback only after the full solution.

Analogy: ORM is the teacher who checks only the bottom answer; PRM ticks or crosses every line.

### How a PRM scores steps
- Usually an LLM with a small extra layer, outputting a 0-1 number per step ("how likely is this step correct").
- Input for each step: question + all previous steps + this step (a step is correct only in context, e.g. 32-16=16 is right only if 16 is the true cost).
- In practice it reads the whole solution once and scores at each marker token.
- PRM on A: 0.97, 0.95. On B: 0.06, 0.10, so it pinpoints Step 1 of B.
- Solution score: **minimum** step score (A 0.95, B 0.06) or **product** of step scores (A 0.97x0.95=0.92, B 0.06x0.10=0.006).

### Training the PRM
Needs solutions with per-step labels.
- **Human labels** — PRM800K. High quality; very slow and costly (experts for hard math).
- **Automatic labels** — a good step is one from which the LLM can still reach the correct answer. From a step, finish the solution 8 times, count how many reach the right answer, use the fraction as label. A Step 1: 7/8 = 0.875 (good). B Step 1: 1/8 = 0.125 (bad). Use as soft labels or threshold, but "correct if at least one finished solution works" would wrongly mark B's step 1 as correct, so choose the rule carefully. Needs only the final answer (Math-Shepherd). Cheap, scales to millions; noisy (bad step can luck into the answer, good step can fail later).

Then compare predicted scores to labels and update parameters.

### Using a PRM
1. **Best-of-N** — sample e.g. 16 solutions, combine step scores, keep the top. In OpenAI's "Let's Verify Step by Step", PRMs picked correct solutions more often than ORMs on hard math, partly by rejecting lucky ones like B.
2. **Step-wise search (beam search guided by PRM)** — LLM writes 4 versions of Step 1; PRM scores (0.91, 0.12, 0.78, 0.30); keep best 2; extend those; repeat. Bad paths dropped early, saving compute; a form of Test-Time Compute.
3. **RL with step rewards** — ORM gives one reward at the end; PRM gives a dense reward per step ("Step 1 good, 2 good, 3 bad"), which can speed learning if scores are accurate.

### ORM vs PRM
| Point | ORM | PRM |
|---|---|---|
| Checks | Only final answer | Every step |
| Scores | One per solution | One per step |
| Finds wrong step | No | Often |
| Lucky correct answers | High score | Usually caught |
| Check while writing | No | Yes |
| Label cost | Low | High |

## Diagram(s)
### PRM-guided beam search
```mermaid
flowchart TD
    Q["Question"] --> W["LLM writes 4 versions of Step 1"]
    W --> S["PRM scores:<br/>1a 0.91, 1b 0.12, 1c 0.78, 1d 0.30"]
    S --> K["Keep 1a and 1c"]
    S --> D["Drop 1b and 1d"]
    K --> N["LLM writes next step<br/>for 1a and 1c"]
    N --> W
```

### Automatic step labeling
```mermaid
flowchart LR
    A["Take a step"] --> B["Finish solution 8 times"]
    B --> C["Count correct final answers"]
    C --> D["Fraction is the step label<br/>e.g. 7/8 = 0.875"]
```

## Trade-offs & Pitfalls
- Step labels: costly with humans, noisy when automatic.
- "Step" is ambiguous (3 steps vs 10 for the same work).
- Best on tasks with clear steps and answers (math, code); hard for open tasks like story writing (and automatic labels need a known final answer).
- Reward hacking: LLM writes steps that look right to the PRM but are not, or many easy filler steps (restating the question) that always score high.
- Extra cost: a second model reads every step.
- Many reasoning models are still trained with rule-checked final-answer rewards (match number, run tests); PRMs are used more at answer time to pick and guide solutions.

## Key Takeaways
- ORM scores the outcome; PRM scores the process step by step.
- ORMs reward lucky wrong reasoning and cannot locate errors; PRMs can.
- A PRM scores each step given question and prior steps, at marker tokens.
- Solution score = min or product of step scores.
- Labels: human (PRM800K, accurate, costly) or automatic rollouts (cheap, noisy; Math-Shepherd).
- Uses: Best-of-N, PRM-guided beam search (test-time compute), dense rewards in RL.
- Risks: reward hacking, ambiguous steps, extra compute; best for math and code.
- Generative PRMs write a check first for more accurate scores.
