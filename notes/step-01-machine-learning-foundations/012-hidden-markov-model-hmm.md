# How does a Hidden Markov Model work?

> **Step 1: Machine Learning Foundations** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/hidden-markov-model-hmm)

## TL;DR
A Hidden Markov Model (HMM) guesses a hidden sequence (e.g. weather) from a sequence of visible clues (e.g. a friend's activities). It is defined by start, transition and emission probabilities. The Forward algorithm gives the probability of the clue chain, Forward-Backward gives per-day state beliefs, and Viterbi finds the single best hidden chain.

## Key Concepts
- **Hidden** — the real thing we care about cannot be seen directly.
- **Markov** — the next hidden state depends only on the current hidden state, not the long history.
- **States** — hidden things (Sunny, Rainy). **Observations** — visible clues (Walk, Shop, Clean).
- **Start probabilities** — how likely each state is on day one.
- **Transition probabilities** — how the hidden state changes day to day.
- **Emission probabilities** — how likely each clue is, given a hidden state.
- **alpha** — probability of all clues so far, ending in this state today.
- **beta** — probability of all future clues after today, given this state today.
- **Back pointer** — in Viterbi, remembers which previous state the best path came from.

## How It Works

### Why HMM
We cannot see the weather in a faraway city but a friend reports daily Walk, Shop or Clean. Each hidden state produces a visible clue; from the clue chain we guess the hidden chain.

### The three parts (fully describe an HMM)
Example numbers:

| Start | Sunny | Rainy |
|---|---|---|
| P | 0.6 | 0.4 |

| Transition (from \ to) | Sunny | Rainy |
|---|---|---|
| Sunny | 0.8 | 0.2 |
| Rainy | 0.4 | 0.6 |

| Emission | Walk | Shop | Clean |
|---|---|---|---|
| Sunny | 0.6 | 0.3 | 0.1 |
| Rainy | 0.1 | 0.4 | 0.5 |

Each row sums to 1. Observed clues: Day 1 Walk, Day 2 Shop, Day 3 Clean.

### The three questions
1. How likely is the whole clue chain? → Forward algorithm.
2. How likely is each hidden state on a single day, given all clues? → Forward-Backward.
3. What is the single best hidden chain overall? → Viterbi.

### Forward algorithm
- Naive: enumerate all sequences and sum; 2 states, 3 days = 8, but 2 states, 30 days = over one billion.
- Forward: move one day at a time keeping alpha per state, reusing yesterday's work.
- Day 1: alpha1 = start x emission. $\alpha_1(\text{Sunny}) = 0.6 \times 0.6 = 0.36$, $\alpha_1(\text{Rainy}) = 0.4 \times 0.1 = 0.04$.
- Next days: add all incoming paths, then multiply by today's emission.

$$
\alpha_2(\text{Sunny}) = (0.36 \times 0.8 + 0.04 \times 0.4) \times 0.3 = 0.304 \times 0.3 = 0.0912
$$

- Total probability of the clue chain = sum of alpha over states on the last day: $\alpha_3(\text{Sunny}) + \alpha_3(\text{Rainy})$.

### Backward algorithm
- Reverse of Forward: start at the last day, move back; beta = probability of future clues given the state today.
- Combining both answers question 2 (Forward-Backward):

$$
P(\text{state at } t \mid \text{all clues}) \propto \alpha(t, \text{state}) \times \beta(t, \text{state})
$$

- Example use: was day 2 more likely Sunny or Rainy?

### Viterbi algorithm
- Picking the best state per day independently can fail: those picks ignore how days link and may not form a valid best path.
- Same as Forward but with max instead of sum: keep only the best incoming path per state, and store a back pointer.
- Day 1 same as Forward (0.36, 0.04). Day 2:

$$
v_2(\text{Sunny}) = \max(0.36 \times 0.8,\ 0.04 \times 0.4) \times 0.3 = 0.288 \times 0.3 = 0.0864
$$

- Continue to the last day, pick the highest final score, then backtrack through the pointers.
- Result for Walk, Shop, Clean: Sunny, Sunny, Rainy (Walk and Shop fit sunny; Clean fits rainy).
- Code: init `score[s] = start[s] * emit[s][clue0]`; for each later clue and state, `best_prev = argmax(score[prev] * trans[prev][cur])`, new score times emission, store `back`; finally take the best last state and follow pointers backward. Prints `['Sunny', 'Sunny', 'Rainy']`, matching the hand result.

### Where HMMs are used
Hidden thing vs visible clue:
- Speech recognition (classic): words vs sounds.
- Part-of-speech tagging: noun/verb vs written words.
- Gene/DNA analysis: gene regions vs DNA letters.
- Finance: market mood vs prices.
- Handwriting recognition: intended letters vs pen strokes.

## Diagram(s)

### HMM structure
```mermaid
flowchart LR
    S1["Day 1 state"] -->|"transition"| S2["Day 2 state"]
    S2 -->|"transition"| S3["Day 3 state"]
    S1 -->|"emission"| O1["Walk"]
    S2 -->|"emission"| O2["Shop"]
    S3 -->|"emission"| O3["Clean"]
```

### Forward vs Viterbi
```mermaid
flowchart TD
    A["Incoming paths from yesterday"] --> B{"Which algorithm?"}
    B -->|"Forward"| C["Sum all paths"]
    B -->|"Viterbi"| D["Keep best path + back pointer"]
    C --> E["Total probability of clue chain"]
    D --> F["Backtrack to best hidden chain"]
```

## Trade-offs & Pitfalls
- Brute-force enumeration explodes exponentially with sequence length; Forward/Viterbi avoid it by reusing work.
- Greedy per-day best state can give an invalid or non-best overall path; use Viterbi.
- Markov assumption: only the current hidden state matters for the next one.

## FAQ
- Forward vs Viterbi? → Forward sums incoming paths (total clue-chain probability); Viterbi keeps the best path with back pointers (most likely hidden chain).
- Why not pick the best state each day? → Ignores transitions between days; may not form a best connected path.
- Why not list all sequences? → 8 for 3 days, over a billion for 30 days with 2 states.
- Meaning of Markov? → Next hidden state depends only on the current one.

## Key Takeaways
- HMM links a hidden state chain to a visible observation chain.
- Three parts: start, transition, emission probabilities.
- Forward (alpha) computes the probability of the observed chain efficiently.
- Backward (beta) plus alpha gives the belief for a single day's state.
- Viterbi replaces sum with max, stores back pointers, and backtracks to the best chain.
- Worked example: Walk, Shop, Clean gives Sunny, Sunny, Rainy.
- Classic uses: speech, POS tagging, DNA, finance, handwriting.
