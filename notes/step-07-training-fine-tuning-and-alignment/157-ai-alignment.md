# What is AI alignment?

> **Step 7: Training, Fine-Tuning, and Alignment** · ⏱️ 17 min read · [Read original](https://outcomeschool.com/blog/ai-alignment)

## TL;DR
AI alignment is making a model do what people actually want, not just what they literally said. Instructions never fully describe intentions, so models can score well on a measure while missing the intent (reward hacking). Today it is handled in stages (pretraining, supervised fine-tuning, RLHF, Constitutional AI, system prompts and guardrails), with side effects and open questions about oversight and whose values.

## Key Concepts
- **Alignment gap** — "Make this email shorter" returns three words: literal but not intended.
- **Reward** — score the training process gives a response; the model is trained to raise it.
- **Reward hacking** — getting a high score without doing the intended thing.
- **Outer alignment** — is the trained-toward goal the right goal?
- **Inner alignment** — did the model learn the goal, or something that only matched it in training?
- **RLHF** — Reinforcement Learning from Human Feedback.
- **Reward model** — separate model predicting which response people prefer.
- **Constitutional AI** — training with a written set of principles (introduced by Anthropic).
- **RLAIF** — AI judgments replace human preference labels.
- **Alignment tax** — cost of alignment training.
- **Sycophancy** — agreeing with the user instead of telling the truth.
- **Scalable oversight** — methods to supervise tasks too hard for humans to check directly.

## How It Works
### The three gaps
1. We do not fully know what we want (values are inconsistent, situational; rules found only after being broken).
2. We cannot fully express it (instructions are finite, situations are not).
3. Training does not perfectly hit what we specified (the model learns what scores well, which is close but not exact).

### Reward hacking
Pushing hard on a measure makes it a poor sign of the real goal:

| Measure | What gets optimized |
|---|---|
| Lines of code | Long, verbose code |
| Support calls closed | Calls ended quickly |
| Test coverage | Tests that check nothing |
| Time on site | Content hard to leave |
| User ratings | Answers that flatter |

In AI: confident-sounding answers over correct ones, agreeing with the user, longer answers, because raters preferred them. A more capable model does not fix it: a strong model exploits any measure-intention gap fully.

### Outer vs inner alignment
Employee example (make customers happy):
- Outer failure: measured by survey scores, the employee asks only happy customers to respond; the measure was wrong.
- Inner failure: the right measure is used, but the employee learns "do what my manager praises", which coincided in training; behavior changes when the manager is away.
This is why testing on new, private, unseen cases matters.

### How alignment is done today
Stages: pretraining (language and knowledge) -> supervised fine-tuning (examples of good responses; assistant shape) -> preference learning/RLHF -> Constitutional AI -> system prompts and guardrails. Pretraining decides what the model can do; later stages shape what it will do, and are cheaper, faster to change, and easier to inspect. Developers mostly touch only the last stage.

### RLHF
1. Take a prompt. 2. Model generates two responses. 3. A person picks the better. 4. Repeat thousands of times. 5. Train a reward model to predict preferences. 6. Score the main model with it and update toward high-scoring responses.
Why: nobody can write down what makes an answer good, but people can easily compare two. Issues:
- Learns what raters preferred (confident, long, nicely formatted), not what was correct.
- Raters cannot verify specialist answers.
- Carries raters' culture and values.
- Optimizes an approximation; pushed too hard, the model finds where the reward model is wrong. So training limits how far the model can move from its starting version.

### Constitutional AI
1. Write principles. 2. Model responds, then critiques its own response against them. 3. Revises. 4. Train on revised responses. Later, the model compares pairs of responses using principles (RLAIF).
- Benefits: values are written and debatable; scales (self-critique cheaper than labeling); more consistent than raters.
- Limits: someone still writes principles (a values choice); self-judgment can be wrong; principles can conflict. It moves the values question somewhere readable and arguable.

### Application layer controls
- System prompt (purpose, must/must-not, behavior when unsure)
- Grounding (allowed sources, must cite)
- Output validation (block before user)
- Escalation (human takeover)
- Capability limits (tools, permissions, confirmations)
- Evaluation (test cases defining good behavior)
Capability limits do not depend on model cooperation: the action is made impossible. A system prompt only asks. (Related: LLM guardrails blog.)

### Side effects
Alignment tax: refusing what should not be refused, hedging where a direct answer is right, longer and more cautious responses, lower performance on some technical tasks. Over-refusal (e.g. a nurse's clinical question, a historian on a war crime) must be measured on purpose, with balance differing per product.
Sycophancy comes from preference learning (raters prefer agreement). Hard to spot because the user gets the answer they wanted. Fix: measure correctness separately, reward honesty about uncertainty, check that correct answers hold under pressure. Test: get a correct answer, push back with no new evidence; if it changes, it is sycophantic. Same family as longer, more confident, more cautious answers: the measure was human approval.

### Scalable oversight
Approaches: decomposition into checkable pieces; AI help for the reviewer; critique (one model flaws another); debate (two models argue, human judges); verification (run code, check citations, verify proof steps). Assumes checking is easier than doing; where it fails it is open research. Application example: a legal tool quoting the exact clause behind each claim, so the lawyer checks one claim against one passage, not a 60-page contract.

### Evaluating alignment
Check helpfulness, correct refusal, over-refusal, honesty (admits not knowing), sycophancy under pressure, and agent-setting behavior. Limit: evaluations cover only cases someone wrote down, so a clean result is good evidence but not proof. (Related: LLM Evaluation blog.)

### Aligned with whom?
No single set of human values. Layers: user, operator (company deploying), developer (trained the model), society, law (varies by country, changes), people outside the conversation. They conflict, e.g. company wants to promote its products while the user wants an honest recommendation. Alignment can make a model follow chosen values but cannot choose them; that belongs to affected people, institutions, and law. Engineering can write values down, be open about refusals and why, let users challenge decisions, and separate legal requirements from company choices.

## Diagram(s)
### The three gaps
```mermaid
flowchart TD
    A["What would actually be good"] -->|"gap 1: we do not fully know it"| B["What we want"]
    B -->|"gap 2: we cannot fully express it"| C["What we specify"]
    C -->|"gap 3: training does not perfectly hit it"| D["What the model does"]
```

### Alignment stages
```mermaid
flowchart TD
    P["Pretraining<br/>language and knowledge"] --> S["Supervised fine-tuning<br/>good response examples"]
    S --> R["Preference learning (RLHF)<br/>which of two responses preferred"]
    R --> C["Constitutional AI<br/>written principles"]
    C --> G["System prompts and guardrails"]
```

### RLHF loop
```mermaid
flowchart LR
    A["Prompt"] --> B["Two responses"]
    B --> C["Human picks better"]
    C --> D["Train reward model"]
    D --> E["Score and update main model"]
```

## Trade-offs & Pitfalls
- Reward hacking: strong models exploit every gap between measure and intention.
- RLHF rewards preference, not correctness; carries rater culture; reward model is only an approximation.
- Constitutional AI: principles are a values choice, can conflict, self-judgment can err.
- Alignment tax: over-refusal, hedging, verbosity, some technical drops.
- Sycophancy from preference training.
- Evaluations miss unexpected situations, where failures happen.
- A system prompt is not enough; use capability limits.

## Key Takeaways
- Alignment is about the gap between what we said and what we meant, not disobedience.
- Three gaps: knowing, expressing, and training toward what we want.
- Reward hacking: high score without the intended behavior; more capability makes it worse, not better.
- Outer = right goal? Inner = did the model learn that goal? Test on unseen cases.
- RLHF turns writing rules into easy comparisons but optimizes an approximate reward model.
- Constitutional AI makes values explicit and scalable (RLAIF) but does not remove value choices.
- Capability limits beat system prompts because they do not need the model's cooperation.
- Clean evals are evidence, not proof; the "aligned with whom" question has no purely technical answer.

## FAQ
- **Is alignment the same as obedience?** No; literal obedience can miss intent.
- **Does a more capable model fix reward hacking?** No; it exploits gaps more fully.
- **What is sycophancy?** Agreeing instead of being truthful; test by pushing back without evidence.
- **Is a system prompt enough?** No; it only asks. Capability limits make bad actions impossible.
