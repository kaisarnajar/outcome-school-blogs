# How does domain adaptation work?

> **Step 1: Machine Learning Foundations** · ⏱️ 21 min read · [Read original](https://outcomeschool.com/blog/domain-adaptation)

## TL;DR
Domain Adaptation takes a model trained on one domain (source) and makes it work on a different but related domain (target), without training from scratch. It aligns the two domains in feature space using fine-tuning, feature alignment (e.g. MMD) or adversarial training (DANN). It matters because new labeled data is costly, and it underlies how LLMs are adapted to medicine, law and finance.

## Key Concepts
- **Domain** — the world data comes from, with its patterns (daytime vs nighttime photos).
- **Domain shift** — real-use data differs from training data (clean printed digits vs messy handwriting), so the model gets confused.
- **Source domain** — where the model was trained; lots of labels.
- **Target domain** — where we want it to work; few or no labels.
- **Label** — the correct answer attached to data.
- **Feature** — useful information the model extracts (round wheels, windshield, metal body).
- **Maximum Mean Discrepancy (MMD)** — distance score between two feature groups; big = very different, small = similar.
- **Domain classifier / discriminator** — small part that guesses whether a feature came from source or target.
- **Feature extractor** — part of the model producing features.
- **DANN** — Domain-Adversarial Neural Network; uses a gradient reversal layer.
- **Negative transfer** — forcing a match to the target hurts performance.

## How It Works

### Why needed
- A model trained on one domain fails on another; retraining needs new labeled data, which is expensive, slow, sometimes near impossible (a human must label each example).
- So adapt the existing model instead. (Related: data drift vs concept drift in production.)

### Core idea: align the domains
- Make source and target look similar to the model, by working on features, not raw data.
- Before adaptation, source and target features form two separable groups; after, they are mixed and the model cannot tell which domain a feature came from, so it treats both the same. Pull the two domains close in feature space.

### Types (by target labels)

| Type | Labels in target | Difficulty |
|---|---|---|
| Supervised | A small amount | Easier |
| Semi-supervised | Few labeled, many unlabeled | Medium |
| Unsupervised | None | Hardest (and most useful, since it avoids labeling) |

### General recipe
1. Start with a source-trained model (good on source, weak on target).
2. Feed source and target data, inspect extracted features.
3. Measure the gap between source and target features.
4. Adjust the model to shrink the gap while staying good at the task.
5. Repeat until aligned.

### Approach 1: Fine-tuning on target
- Keep the source model's knowledge and train a little more on target data; not starting from zero.
- Pro: simple, works with some labeled target data. Con: needs target labels.

### Approach 2: Feature alignment
- For no target labels: force source and target features to follow the same pattern (similar average and spread).
- Measure the gap with MMD; train to shrink it while still doing the main task.
- No target labels needed, so popular for unsupervised DA.

### Approach 3: Adversarial Domain Adaptation
- Adversarial = two parts competing. A domain classifier tries to tell source from target; the feature extractor tries to fool it.
- When the extractor wins, features from both domains are so alike that even a dedicated detector cannot separate them, so the model performs well on both.
- DANN uses a gradient reversal layer that automatically makes the extractor work against the classifier (see also GANs).

### Code (fine-tuning in PyTorch)
```python
import torch
model = torch.load("source_model.pt", weights_only=False)   # source-trained
optimizer = torch.optim.Adam(model.parameters(), lr=1e-5)   # small LR, gentle update
loss_fn = torch.nn.CrossEntropyLoss()
model.train()
for images, labels in target_dataloader:   # small labeled target data
    loss = loss_fn(model(images), labels)
    optimizer.zero_grad(); loss.backward(); optimizer.step()
```
- Small learning rate avoids destroying existing knowledge. For the unsupervised case add a domain classifier and the adversarial game.

### In LLMs
General internet text is the source domain; medical or legal text is the target (domain shift in text).
- **Domain fine-tuning** — continue training on labeled domain examples (e.g. medical questions with answers).
- **Parameter-efficient fine-tuning** — update only a tiny number of extra parameters; LoRA (Low-Rank Adaptation), and QLoRA to adapt large models on a single GPU in many cases.
- **Domain-adaptive pre-training** — continue training on raw unlabeled domain text (the unsupervised case).
- **Retrieval-based adaptation (RAG)** — fetch domain documents at answer time; the model itself is unchanged.

### Real-world applications
- Self-driving: other city, rain or fog.
- Medical imaging: scans from different hospital machines.
- Speech recognition: different accents, noisy environments.
- Synthetic to real: train on cheap computer-generated images, adapt to real photos.
- LLMs: medicine, law, finance.
- Product reviews: electronics to book reviews.

## Diagram(s)

### Adaptation loop
```mermaid
flowchart TD
    A["Source data + target data"] --> B["Model"]
    B --> C["Extracted features"]
    C --> D["Measure the gap"]
    D --> E["Adjust model to shrink gap"]
    E -->|"repeat until aligned"| B
```

### Choosing an approach
```mermaid
flowchart TD
    A{"Target labels available?"} -->|"some"| B["Fine-tuning on target"]
    A -->|"none"| C{"Method"}
    C --> D["Feature alignment (MMD)"]
    C --> E["Adversarial (DANN)"]
```

### Adversarial game
```mermaid
flowchart LR
    A["Data"] --> B["Feature extractor<br/>hides the domain"]
    B --> C["Features"]
    C --> D["Domain classifier<br/>guesses the domain"]
    D -.->|"compete"| B
```

## Trade-offs & Pitfalls
- Domains must be related; with nothing in common there is no knowledge to carry over.
- A very large domain shift is hard even for good methods; small gaps are easy.
- Negative transfer: pushing too hard, or domains less related than thought, hurts performance.
- Measuring success is hard without target labels; test carefully.
- Fine-tuning needs target labels.

## FAQ
- What is domain shift? → Real-use data differs from training data, so the model errs; DA closes the gap.
- DA without target labels? → Yes (unsupervised DA) via feature alignment or adversarial methods.
- Negative transfer? → Matching the target hurts instead of helps; happens when over-pushed or domains are not related enough.
- Is RAG a form of DA? → Yes, a retrieval-based one that adapts answers without changing the model.

## Key Takeaways
- Domain shift is the gap between training and real-world data; DA bridges it without retraining from zero.
- Source has many labels, target has few or none.
- Core idea: align source and target features so the model cannot tell them apart.
- Fine-tuning for some labels; feature alignment (MMD) and adversarial (DANN) for no labels.
- Unsupervised DA is hardest and most useful.
- LLM adaptation: domain fine-tuning, LoRA/QLoRA, domain-adaptive pre-training, RAG.
- Watch for unrelated domains, huge shift, negative transfer and hard evaluation.
