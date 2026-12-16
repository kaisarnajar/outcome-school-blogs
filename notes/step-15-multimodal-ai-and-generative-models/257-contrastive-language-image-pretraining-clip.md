# How does CLIP work? Connecting Images and Text

> **Step 15: Multimodal AI and Generative Models** · ⏱️ 14 min read · [Read original](https://outcomeschool.com/blog/contrastive-language-image-pretraining-clip)

## TL;DR
CLIP (OpenAI, 2021) turns images and text into embeddings in one shared space so a picture and its description land close together. It is trained contrastively on about 400 million image-caption pairs, learning to match right pairs and separate wrong ones. This enables zero-shot classification with any text label, image search, and reuse as a building block, but it cannot generate text or images.

## Key Concepts
- **CLIP** — Contrastive Language-Image Pre-training. Contrastive = learns by comparing right vs wrong pairs; Language-Image = both modalities; Pre-training = general skills reused for many tasks.
- **Embedding** — list of numbers representing meaning (word, sentence, image); similar meanings give similar numbers. A common CLIP version uses 512 numbers.
- **Cosine similarity** — closeness score: near 1 = same direction (very similar), near 0 = unrelated.
- **Encoder** — part of a model that turns an input into an embedding.
- **Batch** — group of examples the model looks at together.
- **Zero-shot classification** — classifying into labels never trained as labels (zero examples of the task).
- **Typographic attack** — text inside an image fools CLIP.

## How It Works

### Problem with older image models
Fixed label list (e.g. ImageNet: 1,000 labels, about 1.28M labeled photos): train to predict one label per photo. Problems:
- Labeling by hand is costly.
- Labels are fixed; a model trained on dog/cat cannot say "giraffe"; new labels need new photos, labeling and retraining.
- One word says too little ("dog" misses small, brown, wet, running on a beach).

The internet already has billions of images with captions that are richer than a label, so CLIP trains directly on image-caption pairs. CLIP does not write captions or generate images; its job is to score how well text and image match.

### Two encoders
- **Image encoder** — usually a Vision Transformer (reads image as small square patches); some versions use ResNet (older image model).
- **Text encoder** — a Transformer like those in LLMs.
- Each ends with a small layer projecting to the same size (e.g. 512), so embeddings compare directly. At the start of training the two encoders know nothing about each other; training pulls them together.

### Training (contrastive learning)
Example batch of 3 pairs: dog / "a dog playing in the park", pizza / "a hot pizza with cheese", car / "a red car on the road".
1. Image encoder embeds all 3 images.
2. Text encoder embeds all 3 captions.
3. Compare every image with every caption: 3 x 3 = 9 scores.
4. Correct pairs are on the diagonal.
5. Update both encoders so diagonal scores go up and all others go down.

Scores at start look random (about 0.08 to 0.15 everywhere). After training the diagonal wins (about 0.31, 0.33, 0.30 vs off-diagonal 0.02 to 0.09). In real CLIP even a good match has cosine only around 0.3; what matters is that the correct pair beats all wrong ones.

The model learns both "this image goes with this caption" and "not with those others". Real batches had 32,768 pairs: each image must find its one caption among 32,768 and vice versa, a hard task that forces fine details (car colour, what the dog is doing). After 400M pairs, a dog photo lands near "a dog".

### Zero-shot classification
1. Write one sentence per label: "a photo of a dog / cat / horse".
2. Embed the photo and the 3 sentences.
3. Compare image embedding with each text embedding.
4. Pick the highest score (e.g. dog 0.29, cat 0.18, horse 0.11 gives dog).

New label (giraffe) = add one sentence, no retraining. Use "a photo of a dog" rather than "dog" because captions are full sentences, closer to training data (prompt engineering for CLIP). Best CLIP reached about 76% on ImageNet without any ImageNet training photo, matching a ResNet-50 trained on all 1.28M labeled photos.

### Where CLIP is used
- **Image search** — embed the text query, find nearest stored image embeddings (image embeddings computed once, so search is fast).
- **Text-to-image** — many Stable Diffusion versions use the CLIP text encoder to understand prompts.
- **VLMs** — e.g. LLaVA uses the CLIP image encoder to give an LLM image embeddings.
- **Filtering and ranking** — check generated image matches prompt; remove mismatched pairs from datasets.

## Diagram(s)

### CLIP dual-encoder
```mermaid
flowchart TD
    I["Image"] --> IE["Image encoder<br/>ViT or ResNet"]
    T["Text"] --> TE["Text encoder<br/>Transformer"]
    IE --> IM["Image embedding<br/>512 numbers"]
    TE --> TM["Text embedding<br/>512 numbers"]
    IM --> C["Compare: similarity score"]
    TM --> C
```

### Contrastive training and zero-shot use
```mermaid
flowchart LR
    B["Batch of image-caption pairs"] --> G["Grid of all image x caption scores"]
    G --> U["Raise diagonal scores<br/>lower the rest"]
    U --> Z["Trained shared space"]
    Z --> P["Prompts: a photo of a dog / cat / horse"]
    P --> H["Pick highest score"]
```

## Trade-offs & Pitfalls
- Weak at counting ("three" vs "five apples").
- Weak at position/relations ("dog left of cat" vs reverse).
- Typographic attack: apple with paper label "iPod" is called an iPod.
- Learns internet biases from captions.
- Weak at fine detail (similar car models, bird species).
- Does not generate text; only compares. Captioning needs another model.
- Zero-shot is not always best: a model trained on labeled data for one specific task is often more accurate.

Advantages: no manual labeling; any text can be a label; many tasks without extra training; encoders reused widely.

## FAQ
- Can CLIP generate images or captions? -> No; it only compares, but its text encoder feeds models like Stable Diffusion.
- Why "a photo of a dog"? -> Matches caption-style training text.
- Typographic attack? -> Written words in the image mislead CLIP.
- ImageNet zero-shot? -> About 76%, matching ResNet-50 trained on all labeled data.

## Key Takeaways
- CLIP embeds images and text in one shared space using two encoders.
- Trained contrastively on 400M pairs: matched pairs pulled together, mismatched pushed apart.
- Large batches (32,768) make matching hard and force fine-grained learning.
- Zero-shot classification: turn labels into sentences, pick the highest similarity, no retraining.
- Used for search, text-to-image prompt encoding, VLM vision encoders and filtering.
- Weak at counting, spatial relations, fine detail, typographic attacks and bias; cannot generate.
