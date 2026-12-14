# What is a Looped Transformer and How Does It Work?

> **Step 5: Modern LLM Architecture** · ⏱️ 18 min read · [Read original](https://outcomeschool.com/blog/looped-transformer)

## TL;DR
A Looped Transformer reuses the same small block of layers again and again in a loop instead of stacking many different layers. The model gets many thinking steps from few weights, can pick how many loops to run, and reasons silently in latent space. It saves memory, not computation.

## Key Concepts
- **Notes (hidden states)** — per-token lists of numbers that layers improve; change per input. **Weights** are fixed after training (the layer's skill).
- **Block** — a small group of layers (1 or a few) that is looped.
- **Loop** — one full pass of the notes through the block.
- **Input injection** — add the original input notes to the latest notes before every loop so the model does not drift from the question.
- **Adaptive computation** — a confidence score after each loop (e.g. above 0.9) stops looping early; easy inputs stop early, hard ones loop more.
- **Latent-space thinking** — reasoning done in hidden numbers, without writing words (vs chain-of-thought, thinking out loud).
- **Universal Transformer** — 2018 early version of the idea; same block repeated plus adaptive computation.

## How It Works

### Normal Transformer and its cost
Tokens -> notes -> N layers -> final notes -> predict next token. Early layers get simple things (nouns), middle ones connect words (who did what), later ones get deeper meaning. Each layer has its own weights. More thinking steps = more layers = more weights. At 10 million weights per layer: 12 layers = 120M, 48 = 480M, 96 = 960M. More memory, training time, money. Many layers do similar work, so why not reuse one?

### Looping
Analogy: a student uses the same brain on a puzzle, rereading with improved understanding each round; block = brain, notes = understanding, loop = a round.

Example: 1-layer block, 12 loops.
1. Input becomes tokens and basic notes.
2. Notes go through the block, improved.
3. Improved notes go back into the same block.
4. Repeat until 12 runs.
5. Final notes predict the next token as usual.

Normal: `for layer in layers: notes = layer(notes)`. Looped: `for _ in range(num_loops): notes = block(notes)` (one block, same weights).

| | Normal | Looped |
|---|---|---|
| Layers stored | 12 different | 1 block |
| Weights stored | 120M | 10M |
| Thinking steps | 12 | 12 |

Note: calculation is the same (12 block runs = 12 layers); saving is storage memory only.

### Input injection
Notes drift over many loops (the student forgets the question). Fix: `notes = block(notes + input_notes)` each loop (element-wise add), so the block sees both progress so far and the original ask.

### How many loops
A normal model's depth is fixed forever; here `num_loops` can change without touching weights.
1. **Fixed** loops for all inputs (simplest).
2. **Model decides:** a small confidence head trained with the block; if confidence above 0.9, break; `max_loops` is the cap (adaptive computation).
3. **Chosen at use time:** train with varying loop counts, then say "loop 4 times" for quick or "loop 32 times" for hard.

Example: "2 + 3" needs few loops. Train question (9:40 + 2h35m) loosely: loops 1-2 understand words, 3-4 realise to add, 5-6 add 2 h (11:40), 7-8 add 35 min (12:15). Real models are not this neat, but each loop moves closer to the answer. More loops stop helping after a point and waste time.

### Thinking without words
Chain-of-thought writes steps as tokens (more time and cost). A Looped Transformer does silent thinking on notes (latent space). They can be combined. Research suggests number of loops plays a role like number of CoT steps, giving reasoning power without extra tokens.

### Hybrid design
Many modern architectures keep a few normal layers at start and end and loop only a middle block: first layers read, looped middle thinks, last layers write the answer.

## Diagram(s)

### Looped block with input injection
```mermaid
flowchart TD
    I["Input notes"] --> S["Add input notes"]
    S --> B["Shared block<br/>same weights"]
    B --> C{"Confident or<br/>max loops reached?"}
    C -->|"no, loop again"| S
    C -->|"yes"| F["Final notes"]
    F --> P["Predict next token"]
```

### Hybrid layout
```mermaid
flowchart TD
    A["Input"] --> B["First few layers"]
    B --> C["Middle block<br/>looped many times"]
    C --> D["Last few layers"]
    D --> E["Output"]
```

## Trade-offs & Pitfalls
Advantages:
- Fewer weights, so low memory.
- Flexible thinking time with one model.
- Good for step-by-step tasks (math, logic, rules).
- Silent reasoning with no extra tokens.
- Generalises to bigger problems: trained on 5-digit addition, a looped model often handles 10-digit better since it can loop more; normal Transformers have fixed steps.

Disadvantages:
- Same compute per token, not faster.
- Harder to train: a block error repeats and grows each loop (a number growing slightly becomes huge); needs care for stability.
- Knowing when to stop: too early gives wrong answers, too long wastes time.
- Less variety: one block does every job and fewer weights hold fewer facts; fact-heavy tasks favour normal Transformers.
- Harder to inspect than readable chain-of-thought.

### Normal vs Looped
| | Normal | Looped |
|---|---|---|
| Layers | Many different | One small block reused |
| Weights | Per layer | Shared across loops |
| Model size | Grows with layers | Stays small |
| Thinking steps | Fixed at build | Changeable via loop count |
| Compute per token | Depends on layers | Depends on loops |
| Strong at | Storing knowledge | Step-by-step reasoning |
| Training | Stable, well understood | Needs extra care |

## FAQ
- Faster than normal? → No; same compute, only memory saved.
- Same as Universal Transformer? → Universal Transformer (2018) is the early version.
- Use with chain-of-thought? → Yes; loop silently plus write readable steps.
- Why harder to train? → Shared block errors compound across loops.

## Key Takeaways
- Looping reuses one block for many thinking steps, cutting stored weights (e.g. 120M to 10M).
- Compute stays the same; only memory is saved.
- Input injection keeps the original question in view across loops.
- Loop count is flexible: fixed, adaptive (confidence), or chosen at inference.
- It thinks in latent space, giving reasoning without extra tokens.
- Strong at multi-step reasoning, weaker at storing many facts.
- Hybrid designs loop only a middle block between normal layers.
