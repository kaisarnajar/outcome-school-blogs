# What is Teacher Forcing in Sequence Models?

> **Step 2: Deep Learning and Neural Networks** · ⏱️ 7 min read · [Read original](https://outcomeschool.com/blog/teacher-forcing)

## TL;DR
Teacher forcing is a training trick for sequence models: feed the correct previous word as the next input instead of the model's own guess. This keeps training on track, faster and more stable. The catch is exposure bias, which scheduled sampling reduces.

## Key Concepts
- **Sequence model** — produces output one word at a time; each new word depends on the words produced so far.
- **Teacher forcing** — during training, feed the true previous word from the known correct sentence, like a teacher correcting the student after every word.
- **Exposure bias** — mismatch between training (always correct input) and real use (the model's own imperfect output).
- **Scheduled sampling** — mix correct words and own guesses during training, shifting toward own guesses over time.

## How It Works

### Generation and the training problem
- The model's own output is fed back as input for the next step, building a sentence word by word.
- Early in training the model guesses badly. Feeding a wrong guess back makes the next guess start from a mistake, so errors compound into a chain of bigger mistakes. Example: correct "The cat sat on the mat"; model guesses "dog" at word 2, builds on "dog" and ends with "The dog ran away fast". The model gets lost and learns slowly.

### Teacher forcing
- We already know the correct sentence in training, so feed the true word, not the guess.
- Model always builds on correct history, not its own mistakes.

### Example (correct sentence "The cat sat")
- Without teacher forcing: step 1 input "The", guesses "dog" (wrong); step 2 input "dog", builds on the wrong word and goes off track.
- With teacher forcing: step 1 guesses "dog" (error noted); step 2 input is the correct "cat".
- The wrong guess is still recorded as an error to learn from, but does not pollute the next step.

### Exposure bias and scheduled sampling
- At real use there is no teacher; the model must feed back its own guesses, a situation it never practiced, so one early mistake can derail it and it never learned to recover.
- Scheduled sampling: early training mostly correct words (safe, like teacher forcing), later more of its own guesses. Gives a stable start while practicing for real use.

## Diagram(s)

### Training versus real use
```mermaid
flowchart LR
    subgraph T["Training with teacher forcing"]
        T1["Input: correct previous word"] --> T2["Model predicts next word"]
        T2 --> T3["Compare with truth<br/>record error"]
        T3 --> T1
    end
    subgraph R["Real use"]
        R1["Input: own previous guess"] --> R2["Model predicts next word"]
        R2 --> R1
    end
```

## Trade-offs & Pitfalls
- Faster and more stable training, but exposure bias: the model never practiced with its own imperfect output.
- A model trained only with teacher forcing recovers poorly from its own mistakes.
- Teacher forcing applies only in training, not at inference.

## Key Takeaways
- Sequence models feed their own output back as input.
- Early wrong guesses compound if fed back, so training is slow and unstable.
- Teacher forcing feeds the correct previous word instead, giving faster, more stable training.
- Wrong guesses still count as errors to learn from; they just are not fed forward.
- Used only in training, since the correct answer is unknown at inference.
- Exposure bias is the train/use mismatch; scheduled sampling reduces it by gradually feeding more of the model's own guesses.
