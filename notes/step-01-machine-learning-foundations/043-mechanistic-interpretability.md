# How does Mechanistic Interpretability work?

> **Step 1: Machine Learning Foundations** · ⏱️ 19 min read · [Read original](https://outcomeschool.com/blog/mechanistic-interpretability)

## TL;DR
Mechanistic Interpretability reverse engineers a trained neural network into human-understandable parts: features (ideas in activations) and circuits (connected features doing one job). Because neurons are polysemantic due to superposition, sparse autoencoders pull activations apart into clean features, and interventions (steering, activation patching) test whether the labels are really causal. It works for small, specific behaviors but explaining a whole large model is still far off.

## Key Concepts
- **Neuron / weights / activation** — a neuron multiplies inputs by weights, sums, and outputs an activation (how strongly it fired); neurons are arranged in layers.
- **Black box** — we see input and output but not the reasoning; activations are unlabeled numbers.
- **Mechanistic Interpretability** — reverse engineering a trained network into understandable parts (weights are like a compiled app; we recover the "source code"). Unlike methods showing only which input words mattered (see XAI), it wants the whole path inside.
- **Feature** — idea or pattern represented in activations (French text, a number, Python code, Golden Gate Bridge, sad sentence); usually a direction in activation space.
- **Circuit** — small group of features plus connections that perform one specific job.
- **Polysemantic vs monosemantic neuron** — fires for many unrelated things vs one clean idea.
- **Superposition** — model stores more features than neurons by overlapping feature directions.
- **Sparse Autoencoder (SAE)** — helper network that rewrites activations as a combination of a few clean features.
- **Intervention** — changing the model's insides to see the effect on output.
- **Attention head** — lets the current word look back at earlier words and pull information.

## How It Works

### Why we need it
Asking "The capital of France is" gives "Paris", but billions of multiplications happen in between. Black box problems: cannot be sure why an answer was given, cannot find wrong shortcuts, cannot check for hidden harmful behavior, cannot fix a specific bad behavior without guessing.

### Features as directions
A feature is a fixed recipe over neurons. Example: activation [0.9, 0.1, 0.4], "French" recipe [1.0, 0.0, 0.5]:

$$
0.9 \cdot 1.0 + 0.1 \cdot 0.0 + 0.4 \cdot 0.5 = 1.1
$$

A high dot product means the feature is strongly active.

### Circuits
Image models: early layers detect edges and curves, middle layers combine them into "circle" or "fur texture", later layers into "dog's head". Arrows are weights; naming the features and explaining the weights means understanding a circuit (like reading one function in decompiled code).

### One neuron, many jobs
Hope of one neuron = one idea fails: one image neuron fired for cat faces, car fronts, and cat legs. Most neurons in big language models are polysemantic.

### Superposition
- Example: 1,000 neurons but 50,000 ideas; each idea gets its own direction (mix of neurons), overlapping slightly.
- Works because most ideas are rare and rarely co-occur, so sharing causes little confusion.
- Analogy: 10 desks, 40 part-time workers; one desk is "polysemantic".
- Anthropic 2022 "Toy Models of Superposition": tiny networks packed more features than neurons.

### Sparse Autoencoders
- Encoder spreads the activation (1,000 numbers) into many features (50,000, only about 20 non-zero); decoder rebuilds the activation.
- Two training goals: rebuilt activation close to the original, and very few active features. This forces clean single-meaning features.
- Code essentials: `features = relu(encoder(x))`, `rebuilt = decoder(features)`; loss = mean squared rebuild error + `sparsity_weight` times the sum of feature magnitudes (default 1e-3). `d_features` is much bigger than `d_model`; each decoder column is a feature's direction.
- Label features by looking at where they fire strongest (e.g. text about the Golden Gate Bridge).
- Anthropic 2024 "Scaling Monosemanticity" on Claude 3 Sonnet: millions of features (cities, code bugs, famous people, abstract ideas like secrecy or flattery).

### Interventions
1. **Steering** — manually strengthen or weaken a feature while the model runs. Golden Gate feature turned way up: the model mentioned the bridge in almost every answer and claimed to be the bridge ("Golden Gate Claude", released briefly), proving the feature controls behavior.
2. **Activation patching** — paste an activation from one input into a run on another. Clean prompt "The Eiffel Tower is in the city of" gives Paris; corrupted "The Colosseum is in the city of" gives Rome. Patch the clean activation at one layer and position; if the answer flips to Paris, that location carries the landmark's city. Repeat for every layer and position to map where information lives (libraries like TransformerLens provide hooks).

### Real example: induction heads
For "Mr. Dursley ... Mr. ___" the model predicts "Dursley" (Anthropic 2022 in-context learning paper):
1. A previous token head marks each token with the token before it ("Dursley" gets "Mr. came before me").
2. The induction head at the second "Mr." finds the earlier word with that note and copies it.

### Full workflow
1. Pick a behavior. 2. Collect activations. 3. Find features with SAEs. 4. Trace the circuit (Anthropic 2025 attribution graphs automate this for one prompt). 5. Form a hypothesis in plain words (find landmark, look up city, output). 6. Test with interventions; if the result mismatches, revise and repeat.

## Diagram(s)

### Sparse autoencoder
```mermaid
flowchart TD
    A["Model activation<br/>1,000 numbers"] --> B["Encoder"]
    B --> C["Sparse features<br/>50,000 numbers, about 20 non-zero"]
    C --> D["Decoder"]
    D --> E["Rebuilt activation<br/>1,000 numbers"]
```

### Mechanistic Interpretability workflow
```mermaid
flowchart TD
    A["Pick behavior"] --> B["Collect activations"]
    B --> C["Find features (SAE)"]
    C --> D["Trace circuit"]
    D --> E["Form hypothesis"]
    E --> F["Intervention: steering or patching"]
    F --> G{"Matches prediction?"}
    G -->|"no"| E
    G -->|"yes"| H["Hypothesis gains support"]
```

## Trade-offs & Pitfalls
| Works well | Still fails or is hard |
|---|---|
| Clean readable features via SAEs | SAEs do not rebuild activations perfectly, so some work is missed |
| Small specific behaviors (induction heads) | Explaining a whole large model end to end is far from done |
| Cause and effect via steering and patching | Feature labels come from humans or models and can be wrong |
| Finding hidden concepts like deception or bias | Heavy compute and human time per behavior |
| Path to checking safety from inside | Different SAE settings find different features, so the "true" set is unclear |

## Key Takeaways
- Mechanistic Interpretability explains a model by its inner mechanism, not just inputs and outputs.
- Features are directions in activation space; circuits are connected features performing one job.
- Neurons are polysemantic because of superposition: more features than neurons, feasible since ideas are rare.
- Sparse autoencoders expand activations into many sparse features, trained for faithful reconstruction plus sparsity.
- Labels are guesses; prove them with interventions: steering (turn features up or down) and activation patching (swap activations between prompts).
- Induction heads (previous token head plus induction head) are a well-understood circuit that copies earlier patterns.
- The workflow loops: behavior, activations, features, circuit, hypothesis, intervention, revise.
- Limits: imperfect SAE reconstruction, possibly wrong labels, high cost, no full-model explanation yet.
