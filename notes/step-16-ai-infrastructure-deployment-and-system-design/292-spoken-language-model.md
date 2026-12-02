# What is a Spoken Language Model?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 15 min read · [Read original](https://outcomeschool.com/blog/spoken-language-model)

## TL;DR
A Spoken Language Model (SLM) learns language directly from speech audio. Speech is turned into discrete speech tokens, a Transformer predicts the next speech token, and a decoder turns tokens back into sound, with no text step in between. This keeps tone, emotion and timing, cuts delay, and allows natural turn-taking.

## Key Concepts
- **Spoken Language Model** — predicts what comes next in speech, as a text LLM does for text. A text LLM learns from reading, an SLM from listening.
- **Speech token** — a small piece of sound turned into a number.
- **Sample** — loudness of the sound wave at one tiny moment. Speech models often use 16,000 samples per second.
- **Speech Tokenizer** — audio to speech tokens. **Speech Decoder** — speech tokens back to audio.
- **Semantic tokens** — capture mostly what is said (e.g. HuBERT + k-means).
- **Acoustic tokens** — capture how it sounds (voice, tone, recording quality). They come from a neural audio codec that compresses and rebuilds audio.
- **Full-duplex model** — listens and speaks at the same time. Example: Moshi from Kyutai.

## How It Works

### The problem with speech-to-text first
The common voice assistant is a pipeline: Speech-to-Text, then Text LLM, then Text-to-Speech. Problems:
1. **Lost non-word information** — tone, emotion, speed, pauses, laughter, stress. "I am fine." said happily or sadly becomes the same text.
2. **Delay** — each model waits for the previous one, and the waits add up.
3. **Unnatural turn-taking** — "hmm", "yeah" and interruptions are hard for a pipeline that waits for text at every step.

### Three parts
Speech Tokenizer, then Language Model (predicts next token), then Speech Decoder.

### Turning speech into speech tokens
One second of speech is only 2-3 words but 16,000 numbers, so it must be made short and meaningful. Analogy: a box of 100 crayons, where each patch of a photo is replaced by the number of its closest crayon.
1. Cut audio into tiny slices, e.g. 20 ms each (about 50 per second).
2. A trained speech model such as HuBERT describes each slice as numbers. It learned from thousands of hours of speech.
3. Group the descriptions into a fixed number of groups (e.g. 100) with k-means clustering. Each group is like a crayon colour and similar sounds land together.
4. Replace each slice with its group number, e.g. `[23, 23, 87, 87, 87, 5, 61, 61, 14, ...]`. Repeated numbers mean a sound held across slices.

Tokens roughly match small language sounds (like "k" or "a"). No human labelling is needed, since groups are found from unlabeled speech. Many SLMs use semantic tokens for content and acoustic tokens for a natural voice.

### Predicting the next speech token
To a Transformer, speech tokens look like text tokens, so it trains with the same next-token objective on thousands of hours of speech. Wrong predictions update the parameters. To predict well it must learn which sounds form words, which words go together, sentence structure, rising tone at questions (if tokens keep tone), and where people pause. All of this comes from listening only, like a child learning to speak before reading.

Generation: take tokens of what we said, predict the next token, append it, repeat until the reply is complete.

### Turning tokens back into sound
The Speech Decoder is trained to reverse the tokenizer.
- **Semantic tokens** — decoder must fill in the voice itself, often one fixed trained voice.
- **Acoustic tokens** — the codec's own decoder rebuilds voice and tone.

### Types of SLMs
| Type | Learns from | Advantage | Disadvantage |
|---|---|---|---|
| 1. Pure speech LM (e.g. GSLM, Meta AI, 2021) | Speech tokens only | Works for languages with little written text | Natural-sounding but less meaningful, weaker at knowledge and reasoning (less speech data, each token carries little meaning) |
| 2. Speech and text LM | Both, often mixed in one sequence. Often starts from a text LLM and teaches it speech tokens. May emit text beside speech to guide it | Better meaning, knowledge, reasoning | Bigger, costlier to train and run |
| 3. Speech-aware text LM | Speech in, text out | Good for understanding speech and audio QA | Not strictly an SLM, since it does not produce speech |

### Text LLM vs SLM
| Point | Text LLM | SLM |
|---|---|---|
| Learns from | Text | Speech audio, sometimes with text |
| Token | Piece of a word | Short slice of sound |
| Slices per second | Not tied to time | About 12 to 50, per tokenizer |
| Hears tone and emotion | No | Yes, if tokens keep it |
| Replies in | Text | Speech |
| Knowledge and reasoning | Strong | Weaker, unless built on a text LLM |
| Training data | Trillions of tokens | Far less |

An SLM does not replace a text LLM. It adds natural hearing and speaking, and many strong SLMs are built on a text LLM.

## Diagram(s)

### The SLM pipeline
```mermaid
flowchart TD
    A["Input speech"] --> B["Speech Tokenizer<br/>HuBERT + k-means"]
    B --> C["Speech tokens"]
    C --> D["Language Model<br/>Transformer, next token"]
    D --> E["Predicted speech tokens"]
    E --> F["Speech Decoder"]
    F --> G["Output speech"]
    D -->|"append and repeat"| D
```

### Speech token types
```mermaid
flowchart LR
    T["Speech tokens"] --> S["Semantic<br/>what is said"]
    T --> U["Acoustic<br/>how it sounds"]
    S --> S1["HuBERT + k-means"]
    U --> U1["Neural audio codec"]
```

## Trade-offs & Pitfalls
Works well for:
- Low-delay natural voice conversation.
- Understanding emotion, tone and intent from how something is said.
- Replying with fitting emotion.
- Languages with few texts but many recordings.
- Natural turn-taking (hmm, pauses, interruptions).

Struggles with:
- **Long sequences** — one sentence can become hundreds of tokens, so long conversations are expensive and hard to remember.
- **Meaning and reasoning** — pure speech models know less about the world, and long replies can drift off topic.
- **Speaker and noise variety** — voices, accents and noise make the same word look like different tokens.
- **Evaluation** — must judge both what was said and how.

## FAQ
- **Does an SLM need text to learn?** No. Pure speech models (GSLM, 2021) learn from raw audio alone, though many stronger models mix in text.
- **Semantic vs acoustic tokens?** Semantic = content (HuBERT + k-means). Acoustic = voice, tone, quality (neural audio codec). Many models use both.
- **Does it replace a text LLM?** No. It is weaker at knowledge and reasoning unless built on one.
- **Why are long conversations hard?** Speech yields far more tokens than text for the same sentence.
- **What is full-duplex?** Listens and speaks at once, can say "hmm" and stop on interruption (Moshi).

## Key Takeaways
- An SLM does next-token prediction on speech tokens instead of text tokens.
- Pipeline: tokenizer, Transformer LM, decoder, with no text in the middle.
- Skipping text preserves tone, emotion and pauses, and reduces delay.
- Semantic tokens carry content, acoustic tokens carry voice quality, and many models use both.
- Tokens come from HuBERT features clustered with k-means, with no human labels.
- Three types: pure speech, speech plus text, and speech-aware text LMs.
- Full-duplex models listen and speak at once.
- Main weaknesses are long token sequences, weaker reasoning and speaker/noise variety, so the best SLMs sit on top of a text LLM.
