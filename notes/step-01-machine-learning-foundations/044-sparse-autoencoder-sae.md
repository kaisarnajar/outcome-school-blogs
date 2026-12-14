# What are Sparse Autoencoders (SAEs)? How They Find Features Inside LLMs

> **Step 1: Machine Learning Foundations** · ⏱️ 15 min read · [Read original](https://outcomeschool.com/blog/sparse-autoencoder-sae)

## TL;DR
A Sparse Autoencoder (SAE) is a separate model that takes the mixed-up activations inside an LLM and expands them into a much larger code where only a few features are non-zero per token. Each feature can then stand for one clear idea (e.g. "Golden Gate Bridge"), letting us see which ideas the LLM uses and even steer it.

## Key Concepts
- **Activation** — the list of numbers (e.g. 4,096 or more) a token becomes at a layer; holds what the LLM understood. Each position is loosely a "neuron", each number its firing strength.
- **Interpretability** — the field of understanding what happens inside a model.
- **Polysemantic neuron** — fires for many unrelated ideas (e.g. neuron 1,203: cats, red, French, file-opening code). Goal: **monosemantic** (one unit, one meaning).
- **Superposition** — LLM must know millions of ideas but has few thousand neurons per layer, so ideas are packed as patterns across many neurons. Works because most ideas are rare, so few are active at once.
- **Autoencoder** — encoder turns input into a **code**, decoder rebuilds the input; trained to rebuild closely, no labels needed ("auto" = self).
- **Sparse Autoencoder** — code much bigger than input (e.g. 4,096 -> 65,536 features) but only a few (about 50) non-zero per token.
- **TopK SAE** — keeps only the top K strongest features, zeroes the rest. The other way to get sparsity is a penalty per non-zero feature.
- **Automated interpretability** — another LLM names a feature from its top texts, then is tested by guessing where the feature fires from the name alone.
- **Steering** — turning a feature up/down by hand while the LLM runs.

## How It Works

### Why neurons fail
Analogy: 10 shelves, 100 things; shelves hold mixed items. Looking at one neuron shows a mix, so we cannot read the LLM neuron by neuron. We need to unpack the ideas.

### Autoencoder vs SAE
- Normal autoencoder: code smaller than input, forced to compress (e.g. 10,000 pixels -> 50 numbers capturing face shape, hair colour).
- SAE: opposite; large code, few active. Analogy: 100 separate boxes, only a few filled per token. So features can be monosemantic even though neurons are not.

### How the SAE learns features
1. Run the LLM on millions of sentences, save activations from one layer.
2. Encoder turns each activation into features, decoder rebuilds it.
3. Measure (a) distance of rebuild from original, (b) number of non-zero features.
4. Update to shrink both.

The goals conflict: only good rebuild -> many features on, still mixed; only few features -> almost nothing on, bad rebuild. Balanced, the best solution gives each common idea its own feature.

### Tiny example
Activation for "Paris" in "I visited Paris last summer": [1.4, 0.9, -0.3]. SAE with 6 features: only France = 2.1 and past tense = 0.8 non-zero (cats, code, red, food = 0). Decoder directions: France [0.6, 0.4, 0.0], past tense [0.2, 0.1, -0.4].

- 2.1 x France = [1.26, 0.84, 0.00]
- 0.8 x past tense = [0.16, 0.08, -0.32]
- Sum = [1.42, 0.92, -0.32], very close to the original. So the activation is explained as "France plus past tense". Real features have no names; we name them later.

### Naming a feature
1. Pick a feature (e.g. 31,164).
2. Find tokens/texts where it is strongest.
3. Read them, find the common theme (all about Golden Gate Bridge).
4. Name it. Done at scale by an LLM (automated interpretability).

Anthropic on Claude 3 Sonnet found features for famous places, code bugs, a language (Hebrew), and abstract ideas (flattery, secrecy, untrue statements). A feature often works across languages and images (Golden Gate fires in English, Japanese, and a picture).

### Uses
- **Understanding:** see active features behind an answer. E.g. a "male person" feature fires strongly on "doctor" whenever a story always makes the doctor a man, hinting at the bias source.
- **Steering:** add the feature's decoder direction multiplied by a big number to the activation (subtract to turn down). **Golden Gate Claude**: feature turned up very high, model mentioned the bridge in nearly every answer and said it was the bridge when asked its physical form. Shows changing a feature changes output, not just correlation.
- **Safety:** find features for lying, unsafe code, harmful requests; monitor them or turn them down. Turning one down may not fully remove the behaviour since other features can cause it too.

## Diagram(s)

### SAE pipeline
```mermaid
flowchart TD
    A["LLM activation<br/>4,096 numbers, mixed"] --> E["Encoder"]
    E --> F["Features<br/>65,536 numbers, about 50 non-zero"]
    F --> D["Decoder"]
    D --> R["Rebuilt activation<br/>4,096 numbers"]
    F --> N["Name features via top texts<br/>automated interpretability"]
    N --> U["Understand / steer / safety"]
```

### Training balance
```mermaid
flowchart LR
    G1["Good rebuild"] --> B["Balance"]
    G2["Few active features"] --> B
    B --> O["One feature per common idea"]
```

## Trade-offs & Pitfalls
Advantages:
- Turns mixed numbers into mostly human-readable features.
- Learns by itself, no labels.
- Trainable on any layer of almost any model.
- Allows steering, not just understanding.

Disadvantages:
- Heavy compute and storage (activations from millions or billions of tokens).
- Rebuild never perfect; some activation unexplained.
- Some features mixed or hard to name; some are **dead** (never fire).
- **Feature splitting:** small SAE has "animals", bigger one splits into cats, dogs, birds; no single correct feature list.
- Names can be wrong since based on top examples only.
- For tasks like detecting harmful requests, simpler methods can work as well.

## FAQ
- TopK SAE? → Keep top K strongest features per token, zero the rest.
- Labels needed? → No; input is its own target. Names come after training, often by another LLM.
- Feature splitting? → Features change with SAE size, so no single correct list.

## Key Takeaways
- Activations are unreadable because neurons are polysemantic from superposition.
- An SAE uses a bigger but sparse code so each feature can mean one idea.
- Training balances reconstruction quality against sparsity (penalty or TopK).
- Features are named afterwards from their top-activating texts, often by an LLM.
- Decoder directions let us steer the model (Golden Gate Claude).
- Limits: cost, imperfect rebuild, dead features, feature splitting, possibly wrong names.
