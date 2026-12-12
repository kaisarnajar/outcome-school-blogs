# How do you train a turn detection model on conversation data?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 19 min read · [Read original](https://outcomeschool.com/blog/turn-detection-model-training)

## TL;DR
Cut real conversations into pieces, label each "finished" or "not finished", and train a small binary classifier to output a score between 0 and 1. Labels mostly come free from speaker changes and from truncating turns. At runtime, the VAD notices silence and the model decides whether the user is really done, using a tuned threshold.

## Key Concepts
- **Turn detection** (end-of-turn / end-of-utterance model) — decides whether the user has finished so the voice AI can reply.
- **VAD** — small model that only says whether someone is speaking now; no understanding of words.
- **Binary classification** — output near 1 = finished, near 0 = still talking.
- **Threshold** — score cutoff for finished.
- **Balancing the data** — roughly equal finished and not-finished examples.
- **Loss (binary cross-entropy)** — large when the guess is far from the label.
- **Epoch / batch** — one full pass over the data / small group of examples.

## How It Works

### Why silence is not enough
Silence timeout of 500 ms cuts off "I want to book a flight to... umm... Delhi." after "to". A 2 s timeout rarely interrupts but makes every reply 2 s late. We need to know whether the sentence is complete: "What is the weather in" (not finished) vs "What is the weather in Delhi?" (finished) can have identical silence.

### Training examples
Input = what the user said so far, label = finished or not (e.g. "I want to book a flight to" = not finished; "Yes, that works for me" = finished). Humans rarely hand-label.

### Collecting data
Sources: recorded support calls, meetings or interviews, chat logs, public two-person phone datasets. Need transcript with speaker identity; for audio models also audio with word timestamps. Real speech matters: fillers ("umm", "you know"), repeats, half-finished thoughts; a model trained only on clean text does poorly with real users.

### "Finished" examples
When the speaker changes, the previous turn is usually finished, so a full turn is a finished example. Exception: interruptions (next speaker started mid-sentence); use timestamps to find overlaps and exclude those turns.

### "Not finished" examples
Cut a finished turn at a random point before its end ("I want", "I want to book", "I want to book a flight to"). The code removes final punctuation, adds the full turn with label 1, and a random prefix (at least 1 word, fewer than all) with label 0.

Random cuts are too easy, so add hard cases:
- Pauses inside a real turn (same speaker silent then continued), using audio timestamps.
- Filler endings: "I want to book a flight to, umm".
- Trailing joiners: "I need two tickets and".
- Half-spoken numbers: "My phone number is 98765".

Pause labels can be wrong (a finished thought, pause, then a new addition), so humans check a sample and fix labels.

Why remove final punctuation: otherwise the model just looks for the full stop; speech-to-text in a real voice AI does not always add punctuation. Remove or randomize it so the model learns from words. Also balance classes (90% "finished" lets "always finished" score 90%, which is useless).

### Context from the previous turn
"Delhi" after "Which city are you flying to?" is finished; after "Tell me about your trip" it often is not. "98765" is finished for a 5-digit code but not for a 10-digit phone number. So include the previous turn(s) in each example (Agent: ... User: ...). Completeness depends on the question asked.

### Text vs audio input

| | Text-based | Audio-based |
|---|---|---|
| Input | Speech-to-text transcript plus previous turns; usually a small language model fine-tuned | Raw audio of last few seconds via audio encoder plus small classifier |
| Pros | Strong grasp of meaning and grammar | Hears tone: pitch drops at the end, stretched "sooo"/"umm" when thinking |
| Cons | Cannot hear tone; waits for speech-to-text | Needs harder-to-collect audio data |

Audio examples: finished clip ends where the speaker stopped; not-finished clip ends at a mid-turn pause (from timestamps). Training clips must end like live audio (if live audio carries trailing silence but training clips end right after the last word, performance drops). Systems may combine both. The model must be small and fast since it runs at every pause and the AI cannot reply until it answers, so no LLM here.

### Training loop
1. Give an example, e.g. "Agent: Which city are you flying to? User: Delhi" with label 1.
2. Model guesses (say 0.3).
3. Compute loss (binary cross-entropy); high here.
4. Update parameters slightly to reduce loss (next guess maybe 0.5).
5. Repeat over thousands or millions of examples, many epochs.

Code per batch: predictions = model(inputs); loss = loss_fn(predictions, labels); optimizer.zero_grad() clears the previous batch's changes; loss.backward() works out how each parameter must change; optimizer.step() updates them.

Hold out a test set, and keep pieces of the same conversation from landing in both train and test, else results look better than reality.

### Threshold and measurement
Score above threshold = finished. At 0.5: 0.92 for "What is the weather in Delhi" replies; 0.08 for "What is the weather in" keeps listening. Two mistakes: cutting the user off (false "finished") and waiting too long (false "not finished").

| Threshold | Interruptions | Waiting | Feels like |
|---|---|---|---|
| Low | More | Less | Fast, often cuts in |
| High | Less | More | Polite, slow |

Pick by trying many thresholds on the test set and counting both mistakes. Product matters: support agents hearing long account numbers need a higher threshold than quick Q&A, since people pause between digit groups. Also test the hard cases (fillers, trailing "and", half-spoken numbers, short "yes"/"no").

### In a real voice AI
VAD detects short silence, then the model reads the conversation so far. Confident finished: reply almost immediately. Thinks still talking: wait longer; if silence continues even then, reply anyway. The model complements the VAD, does not replace it.

## Diagram(s)

### Building labeled examples
```mermaid
flowchart TD
    A["Real conversations<br/>with transcript and speakers"] --> B["Full turn before speaker change"]
    A --> C["Cut turn early or pause inside turn"]
    B --> D["Label 1: finished<br/>(skip interrupted turns)"]
    C --> E["Label 0: not finished"]
    D --> F["Add previous turn as context,<br/>remove punctuation, balance classes"]
    E --> F
    F --> G["Train binary classifier"]
```

### Runtime decision
```mermaid
flowchart TD
    A["User speaks"] --> B["VAD detects short silence"]
    B --> C["Turn detection model reads conversation so far"]
    C --> D{"Score above threshold?"}
    D -->|"yes"| E["Voice AI replies"]
    D -->|"no"| F["Keep listening, wait longer"]
```

## Trade-offs & Pitfalls
- Pause-derived labels can be wrong; spot-check with humans.
- Punctuation leaks the answer; class imbalance gives useless accuracy.
- Train/test leakage from the same conversation inflates results.
- Training audio must match live audio endings.
- Threshold trades interruptions against waiting; tune per product.
- Model must stay small and fast.
- Text models miss tone; audio models need more data.

## Key Takeaways
- Turn detection is binary classification on "what was said so far" (plus context).
- Speaker changes give "finished" labels; truncating turns gives "not finished" labels.
- Add hard negatives: pauses, fillers, trailing joiners, half numbers.
- Strip or randomize punctuation and balance classes.
- Include the previous turn since completeness depends on the question.
- Text models understand meaning; audio models hear tone; combining is possible.
- Standard training: binary cross-entropy, backprop, held-out test set.
- Choose the threshold from both error types; VAD triggers the model.
