# How do you fine-tune an ASR model on a new domain or accent?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 17 min read · [Read original](https://outcomeschool.com/blog/asr-fine-tuning)

## TL;DR
Fine-tuning an ASR model means training a general speech-to-text model a little more on audio plus correct transcripts from the target domain or accent. Measure WER first, prepare clean matched data, choose what to train (full, frozen part, or LoRA), train with a small learning rate, guard against forgetting, and re-evaluate on both the new and a general test set.

## Key Concepts
- **ASR** — Automatic Speech Recognition: audio in, text out. Models like Whisper have an **encoder** (audio to numbers) and a **decoder** (writes text token by token).
- **Fine-tuning** — continue training a pre-trained model on a small focused dataset (Whisper was trained on about 680,000 hours; we cannot redo that). Analogy: a doctor joining a new hospital learns its terms, not medical school again.
- **Domain** — field with its own words (medicine, law, banking). **Accent** — group's pronunciation.
- **WER** — Word Error Rate.
- **LoRA** — Low-Rank Adaptation: freeze the original, train small added parameters.
- **Catastrophic forgetting** — model gets worse on old skills after fitting new data.

## How It Works

### Why a good model fails
- Rare or missing training audio means weakness. "metoprolol" becomes "metro pro all" (sounds heard right, word rare). A strong regional accent turns "ship" into "sheep".

| Point | New Domain | New Accent |
|---|---|---|
| What is new | Words and phrases | Pronunciation and sounds |
| Typical mistake | Rare word replaced by common words | Common word heard as similar word |
| Weak part | Mostly decoder | Mostly encoder |
| Data needed | Audio with domain terms | Audio from speakers with that accent |

Often both occur together.

### Step 1: Measure WER
- Errors: substitution (S), deletion (D), insertion (I). N = words in the correct transcript. Lowercase and strip punctuation first.

$$
\text{WER}=\frac{S+D+I}{N}
$$

- Example: "start the patient on metoprolol today" vs "...metro pro all today": N = 6, 1 substitution, 2 insertions, 0 deletions, WER = 3/6 = 50%.
- Build a human-transcribed test set from the target setting, never trained on. For accents, test speakers must not appear in training. Record baseline WER.

### Step 2: Prepare audio and transcripts
- Pairs of short clip + exact text.
- Real audio from the target setting (phone calls for phone use).
- Correct transcripts (errors get learned).
- One consistent writing style ("25 mg" vs "twenty five milligrams").
- Short clips (Whisper windows up to 30 s).
- Same format: 16 kHz sample rate.
- Many speakers for an accent (else it learns a few voices).
- Amount: no fixed number; a few hours of good matching audio often gives a clear WER drop. Match quality and transcript correctness matter more than hours.

### Step 3: What to train

| Choice | What is trained | Memory | Forgetting risk |
|---|---|---|---|
| Full fine-tuning | All parameters | High | Higher |
| Freeze one part | Encoder only or decoder only | Medium | Lower |
| LoRA | Small added parameters | Low | Lower |

- Accent: train the encoder. Domain: train the decoder.
- LoRA: small saved result, base untouched; keep one LoRA per domain/accent on one base model.

### Step 4: Train (Whisper with Hugging Face transformers)
- Load processor and model (e.g. whisper-small); `prepare` converts 16 kHz audio to encoder input features and transcripts to token ids (labels).
- Seq2SeqTrainer with learning_rate 1e-5, 3 epochs, batch size 16.
- Small learning rate = slow changes; large one overwrites old knowledge. Too many epochs on small data memorizes clips.
- Data augmentation: background noise, slight speed changes, SpecAugment (mask random time stretches and frequency ranges).

### Step 5: Avoid forgetting
- Mix in general speech audio.
- Small learning rate.
- Early stopping using a separate validation set (stop when its WER stops improving).
- Freeze parts or use LoRA.

### Step 6: Evaluate
- Check the new-domain test set (WER must drop) and a general test set (must stay about same).

| Model | Medical WER | General WER |
|---|---|---|
| Original | 18% | 6% |
| Fine-tuned | 8% | 6.5% |

- For accents, report per speaker group (averages hide bad groups).
- Inspect actual errors; track important domain terms separately (a wrong medicine name is worse than a missed "the").

### Not enough audio
- **Prompting** with domain words (Whisper accepts a text prompt), no training.
- **Synthetic audio** from TTS (helps domain more than accent).
- **Pseudo-labeling**: let the current model transcribe unlabeled target audio, keep confident ones, train on them.
- Real audio with correct transcripts remains the most reliable.

## Diagram

### Fine-tuning workflow
```mermaid
flowchart TD
    A["General ASR model"] --> B["Measure baseline WER on test set"]
    B --> C["Prepare audio + transcript pairs"]
    C --> D{"What to train?"}
    D -->|"Accent"| E["Encoder"]
    D -->|"Domain"| F["Decoder"]
    D -->|"Low memory"| G["LoRA"]
    E --> H["Train with small learning rate"]
    F --> H
    G --> H
    H --> I["Evaluate: new test set + general test set"]
```

## Trade-offs & Pitfalls
- Full fine-tuning: most freedom but most memory and forgetting risk.
- Wrong or inconsistent transcripts are learned as-is.
- Few speakers means the model learns voices, not the accent.
- Too many epochs or high learning rate: memorization or overwriting.
- Synthetic voices rarely match real accents.

## FAQ
- How much audio? A few hours of matched audio often helps; quality over hours.
- Prompting instead? A good first option with little audio; no training.
- Learning rate? Small, e.g. 1e-5; large causes forgetting.
- Why many speakers? Otherwise only a few voices are learned; test speakers must be unseen.

## Key Takeaways
- Fine-tune instead of training from scratch; teach only the new part.
- Domain problems are about words (decoder); accent problems are about sounds (encoder).
- Always measure WER first, with a held-out human-transcribed test set.
- Data quality, consistent style, 16 kHz short clips and many speakers matter most.
- Choose full, frozen-part, or LoRA training by memory and forgetting risk.
- Fight catastrophic forgetting with general data, low learning rate, early stopping, freezing/LoRA.
- Evaluate on both new and general test sets, per speaker group, and on key terms.
