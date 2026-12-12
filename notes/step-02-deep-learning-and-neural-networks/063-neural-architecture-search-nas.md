# What is neural architecture search?

> **Step 2: Deep Learning and Neural Networks** · ⏱️ 13 min read · [Read original](https://outcomeschool.com/blog/neural-architecture-search-nas)

## TL;DR
Neural Architecture Search (NAS) lets a computer automatically design a neural network's architecture instead of a human doing it by hand. A search strategy picks designs from a search space, performance estimation scores them, and the score feeds back to the strategy in a loop. Tricks like weight sharing and cell-based search make it affordable.

## Key Concepts
- **Architecture** — the shape and structure of a network: number of layers, size of each layer, how layers connect.
- **NAS** — computer tries different designs, tests them, and moves toward the best one on its own.
- **Search Space** — the menu of all architectures the search is allowed to build (layer count, widths, types, connections).
- **Search Strategy** — the chooser that decides which design to try next.
- **Performance Estimation** — the grader that trains/tests a design and returns a score.
- **Weight sharing** — one big network containing many small designs that share learned weights.
- **Cell** — a small building block that is searched once and then stacked.

## How It Works
### The problem: hand design is hard
Humans decided layers, widths, layer types and connections by experience and trial and error. Each question has many answers (e.g. 5 to 100 layers, widths 16 to 256), so combinations reach millions or billions of designs. Training even one can take hours or days. Hand design is slow, needs deep expertise, and never guarantees the best.

### The three parts
1. **Search Space** — defines the rules; any design must stay inside them. Example: 3 to 10 layers, width 16/32/64/128, type A or B, straight or skip connections. Too small: the best design may never be allowed. Too big: search takes too long. Choosing it is a balance.
2. **Search Strategy**
   - Random search: simple, but wastes time on bad designs and does not learn from past results.
   - Guided search: uses past scores to move toward good regions. Common kinds:
     - Reinforcement Learning: a controller is rewarded for high scores.
     - Evolutionary algorithms: keep the best designs, mix and mutate them.
     - Gradient-based: make choices smooth so the computer steps toward a good design.
3. **Performance Estimation** — full training is most accurate but takes hours or days per design, so thousands of designs would take months or years. Faster guesses are used instead:

| Method | Time cost | Score accuracy |
|---|---|---|
| Full training | very high | very accurate |
| Train for fewer rounds | low | roughly accurate |
| Train on small data set | low | roughly accurate |
| Reuse learned weights | very low | roughly accurate |

A rough score is usually enough: we only need to know which designs are better than others. (Related: Hyperparameter Tuning with Random Search, Bayesian Optimization, Hyperband.)

### Putting it together
Define the search space, strategy picks a design, estimation trains and scores it, the score returns to the strategy, repeat. At the end, take the best design and train it fully for real use.

### Making the search faster
Early NAS needed hundreds of GPUs for days or weeks.
- **Weight sharing** — train one big network once; the small designs inside reuse its weights.
- **Cell-based search** — search for one small cell, then stack many copies to build the full network; the search space is far smaller.

### Why it matters
- Saves human effort of expert hand design.
- Can discover designs humans would not think of.
- Fits special needs: ask for accurate, small, and fast to get a network for a low-battery mobile phone (links NAS to smaller, more efficient models).

## Diagram(s)
### The NAS loop
```mermaid
flowchart TD
    A["Search Space<br/>(menu of allowed designs)"] --> B["Search Strategy<br/>(picks a design)"]
    B --> C["Performance Estimation<br/>(trains and scores it)"]
    C -->|"score feeds back"| B
    C -->|"search ends"| D["Best design<br/>trained fully for real use"]
```

### Cell-based search
```mermaid
flowchart LR
    A["Search for one good cell"] --> B["Stack many copies of the cell"]
    B --> C["Full network"]
```

## Trade-offs & Pitfalls
- Search space size: too small misses the best design; too big makes search too slow.
- Accuracy vs time in scoring: rough scores are cheap but not exact; the final design must still be fully trained.
- Early NAS was extremely costly (hundreds of GPUs for days or weeks), so few teams could afford it.
- Random search does not learn from history.

## Key Takeaways
- NAS = computer designs the network architecture instead of a human.
- Three parts: search space (menu), search strategy (chooser), performance estimation (grader), running in a loop.
- Guided strategies (RL, evolutionary, gradient-based) beat random search by learning from past scores.
- Full training per design is too slow, so rough estimates (fewer rounds, small data, reused weights) are used.
- Weight sharing and cell-based search cut the cost sharply.
- After the search, fully train the best design.
- NAS can target accuracy plus small size and speed for devices like phones.
