# How does contextual biasing teach ASR to recognize rare words?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 17 min read · [Read original](https://outcomeschool.com/blog/contextual-biasing-in-asr)

## TL;DR
Contextual biasing gives an ASR model a short, situation-specific list of likely words (contacts, product names, medicines) so it hears rare words correctly instead of picking a common lookalike. It works by changing next-token scores, either by adding a bonus at the final scores (shallow fusion) or by letting the model read the list itself (deep biasing). No retraining per user is needed, but long lists and too-strong bonuses cause false insertions.

## Key Concepts
- **ASR** — Automatic Speech Recognition: audio to written words, one token at a time (a token is a word or word piece like "Ama").
- **Token scoring** — at each step the model scores every possible next token from the audio and text so far; picks the best, or keeps a few best options (beam).
- **Rare / out-of-vocabulary words** — words seen very few times or never in training: names, products, technical terms, places.
- **Contextual biasing** — give a list of likely words for the current situation and push the model to prefer them; the model is not retrained.
- **Bias list (context, phrase, or hint list)** — the list; a few to thousands of phrases, changes per user and situation.
- **Shallow fusion** — add a bonus to scores of tokens that start or continue a list phrase.
- **Prefix tree** — tree where each path spells one list phrase token by token; shared starts share a path.
- **WFST / failure arc** — research structure for the prefix tree; the "take the bonus back" path is the failure arc.
- **Deep biasing** — the list goes inside the model, trained to read it (e.g. CLAS, Contextual Listen, Attend and Spell, Google, 2018).
- **Bias encoder** — part of the model that turns each phrase into an embedding.
- **no-bias option** — special entry meaning no list phrase matches.

## How It Works

### Why ASR struggles with rare words
- Saying "Call Amaya" yields "Call Maya": the model heard "Maya" often and "Amaya" rarely or never, so with unclear audio common words win.
- Rare words are often the most important ones (wrong person gets called).
- Retraining is not an option: every user has different contacts, every company different names, new words appear daily.

### Approach 1: Fix text after recognition
- Write text normally, then compare with the bias list and replace close matches (post-processing or spelling correction); "Maya" is replaced by "Amaya".
- Works for simple cases only. The model decided without the list, so information in the audio is already lost (e.g. "Call a maya" or a very different-sounding word leaves little to work with).
- Can break correct text if the user really said "Maya".

### Approach 2: Shallow fusion
Model is untouched; add a bonus to tokens that start or continue a list phrase. Example "Call Amaya", after "Call":

| Token | Model score | After bonus (+2.0 on "Ama") |
|---|---|---|
| "Maya" | 6.0 | 6.0 |
| "a" | 5.5 | 5.5 |
| "Ama" | 5.0 | 7.0 (wins) |

1. Without biasing "Maya" wins (the mistake).
2. "Ama" starts "Amaya" in the list, gets the bonus, and wins.
3. Next token "ya" completes "Amaya", also gets the bonus; final text "Call Amaya".
- The model still listens to audio: if the user said "Call Rahul", the audio score of "Ama" would be very low and a small bonus would not win.
- "Shallow" because the list is fused only at the final scores; the model's inside knows nothing about it.
- Bonus size matters: too small and the rare word still loses; too big and list words appear when not said (writes "Amaya" for "a mayor").
- Services expose this: Google Cloud Speech-to-Text speech adaptation takes phrases with a boost value each.

### Prefix tree and taking the bonus back
- Problem: list has "Amaya", user said "Amazon". "Ama" gets the bonus, then "zon" fails; the bonus was undeserved.
- List stored as prefix tree (example: "Amaya", "Amani", "Rahul"; "Amaya" and "Amani" share "Ama").
- Tracking while decoding:
  - Token follows a tree path: move down one step and give the bonus.
  - End of a path: full phrase complete, keep the bonus.
  - No match: go back to the tree start and take back the partial bonus.
- So "Amazon" ends with the same score as with no biasing; only complete phrases keep the bonus.
- Limit: a bonus only helps a token the model already scored decently; if "Ama" is scored very low (never heard anything like it), it cannot be saved. Also the model itself does not understand the list.

### Approach 3: Deep biasing
1. Bias encoder turns each phrase into an embedding (spelling information in usable form), trained jointly with the model.
2. At every step the model attends over the audio and all phrase embeddings; attention gives each phrase a weight (weights sum to 1).
3. The weighted mix of phrase embeddings plus audio picks the next token.
- Example attention for "Call Amaya": Amaya 0.85, Amani 0.05, Rahul Verma 0.02, no-bias 0.08. For "What is the weather today?" most weight goes to no-bias and the sentence is written normally.
- Training: each clip gets a random bias list, sometimes with phrases from the correct text, sometimes only random phrases, so the model learns to pick the right phrase and to ignore the list when nothing matches.
- Trained once; any new list at use time works, including names never seen in training.
- Often uses the list better than shallow fusion, but needs a specially trained model, attention costs more compute and spreads thin for thousands of phrases, and similar-sounding phrases ("Joan" vs "John") confuse it.
- Some systems combine both: deep biasing inside plus shallow fusion at the scores.

### Prompting as biasing
- Models like Whisper take a text prompt as text that came just before the audio. Prompt "Meeting notes with Amaya and Siobhan about the Kubernetes migration." makes those words more likely to be spelled correctly.
- Not a bias list with bonuses, but same goal: context makes the model lean toward those words.
- Length limit: Whisper looks only at the last 224 tokens of the prompt, so no very long lists.

### Shallow fusion vs deep biasing

| Point | Shallow fusion | Deep biasing |
|---|---|---|
| Where the list is used | Only at final scores | Inside the model |
| Needs special training | No | Yes |
| Works with any ASR model | Yes | No, only models trained for it |
| Control over strength | Easy, set the bonus | Harder, model decides |
| Helps a token the model barely considers | Rarely | Often |
| Cost for very long lists | Low | Higher |

## Diagram(s)

### Shallow fusion with a prefix tree
```mermaid
flowchart TD
    A["Next-token scores from the model"] --> B{"Does the token follow a path in the prefix tree?"}
    B -->|"yes"| C["Move one step down and add bonus"]
    B -->|"no"| D["Reset to tree start and take back partial bonus"]
    C --> E{"End of a phrase?"}
    E -->|"yes"| F["Phrase complete: keep bonus"]
    E -->|"no"| G["Continue to next token"]
    D --> G
    F --> G
```

### Deep biasing (CLAS-style)
```mermaid
flowchart LR
    A["Bias list phrases"] --> B["Bias encoder"]
    B --> C["Phrase embeddings + no-bias"]
    D["Audio + text so far"] --> E["Attention over phrases<br/>weights sum to 1"]
    C --> E
    E --> F["Mixed embedding + audio"]
    F --> G["Pick next token"]
```

## Trade-offs & Pitfalls
Works well when:
- The list is short and clearly related to the situation (phone contacts).
- Rare words are names or terms not seen enough in training.
- The list changes often and retraining is impossible.

Fails or causes problems when:
- The list is too long (thousands of phrases, many sound like normal words) and list words get written when not spoken.
- The bonus is too strong; list words beat clear audio of other words.
- Two list phrases sound alike ("John" and "Joan").
- Post-processing correction can wrongly change correct words.
- Shallow fusion cannot rescue a token the model scores very low.
- In practice: keep the list short and relevant, and tune the bonus with real audio.

## FAQ
- **Retrain per user?** No; supply a different list at use time. Deep biasing needs a model trained once with this ability, then accepts any list.
- **Names never heard in training?** Deep biasing can; shallow fusion only helps tokens already scored decently.
- **Combine shallow fusion and deep biasing?** Yes; deep biasing reads the list inside, shallow fusion adds a bonus at final scores.
- **How long should the list be?** Short and relevant; long lists cause false insertions and, in deep biasing, more compute and diluted attention.

## Key Takeaways
- ASR picks tokens by score, so common words beat rare ones; contextual biasing changes those scores using a situation-specific list.
- No retraining per user: only the bias list changes at use time.
- Post-processing fixes are weak because audio information is already lost and correct words can be broken.
- Shallow fusion adds a bonus to list-matching tokens at final scores; it works with any model but cannot save near-zero-score tokens.
- A prefix tree with failure arcs takes the bonus back on failed partial matches, so only complete phrases keep it.
- Deep biasing encodes phrases and attends over them (with a no-bias option), and handles unseen names, but needs special training and struggles with long lists and similar sounds.
- Prompting (e.g. Whisper, last 224 tokens) is a lightweight form of biasing.
- Keep lists short and relevant, and tune the bonus on real audio.
