# How does an LLM learn to understand speech with an audio encoder and adapter?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/audio-encoder-and-adapter)

## TL;DR
An LLM cannot read raw sound. An audio encoder turns a spectrogram into vectors, and a small adapter shortens them and projects them into the LLM's token-embedding space. The LLM reads these "audio tokens" like text tokens. Training is staged: first only the adapter learns (transcription), then the model learns instruction following on audio.

## Key Concepts
- **Embedding table / embedding** — token lookup that gives the vector the LLM actually works with.
- **Spectrogram** — picture of which pitches are present at each moment. **Log-mel spectrogram** spaces pitches as the human ear hears them (original Whisper: 80 bands, one slice per 10 ms).
- **Audio encoder** — network turning a spectrogram into a sequence of vectors, one per short time step.
- **Adapter (also projector or connector)** — small network between encoder and LLM that shortens the sequence and maps vectors to LLM size and space.
- **Audio token** — one adapter output vector, the same size as LLM token embeddings but not a vocabulary word.
- **Frozen** — parameters do not change. **LoRA** — adds a few new parameters and trains only those.

## How It Works

### Why an LLM cannot hear
The LLM sees text as tokens, then embeddings, one vector per token. A recording is a long list of air-pressure values with no tokens and no embedding table. Speech-to-text first works but throws away tone, emotion, pauses and background sound ("I am fine" looks the same happy or angry). The fix is to turn speech directly into embeddings the LLM can read.

### Three parts
Speech, then Audio Encoder (hears and makes vectors), then Adapter (converts to LLM-like vectors), then LLM (reads them with any text and writes the answer). Analogy: encoder is a French speaker who understood the sound, LLM is an English speaker who answers, adapter is the translator.

### How sound becomes numbers
- Microphone wave is measured 16,000 times per second, so 10 s equals 160,000 numbers. Raw numbers are hard to learn from.
- Cut audio into overlapping slices (e.g. 25 ms long, new one every 10 ms), measure the strength of each pitch, and place slices side by side to get a spectrogram. "s" has high pitches, "o" has lower-pitch energy.

### Audio encoder
Usually a Transformer encoder:
1. A few convolution layers slide over the spectrogram, combine nearby slices and reduce time steps.
2. Transformer layers with Self Attention let each moment use context from before and after.
3. Output is one vector per time step.

Whisper encoder: 50 vectors per second (one per 20 ms), so 10 s equals 500 vectors. It is pretrained earlier on lots of speech, often as part of speech-to-text, so vectors capture word sounds and often some tone and noise. We reuse it rather than train from scratch.

### Adapter
Three problems it solves:
1. **Wrong size** — e.g. 1,280 vs the LLM's 4,096.
2. **Different "language"** — numbers mean different things even if sizes match.
3. **Too many vectors** — 500 vectors for about 25 words, which is slow and memory-hungry.

Typical adapter:
1. **Shorten** — join every 4 neighbours (or pool by averaging, or use a strided convolution). 500 vectors becomes 125.
2. **Project** — one or two linear layers to LLM size.

Numbers: 500 x 1,280, group by 4, then 125 x 5,120, linear layers, then 125 x 4,096 audio tokens. Another design uses a few learned query vectors that pick information from the audio by attention and give a fixed number of outputs. Vision-Language Models use the same idea for image patches.

### Audio and text together
Audio tokens are placed inside the normal embedding sequence, with marker tokens for audio start and end. Example: text "What is the speaker asking?", then audio start, 125 audio tokens, audio end. The LLM attends over all vectors and predicts the answer token by token, e.g. "The speaker is asking about today's weather." It never hears the sound, only the prepared tokens.

### Training
The adapter starts random, so its output is noise.

**Stage 1: teach the adapter to translate**
- Audio encoder frozen, LLM frozen, only adapter trained.
- Data: speech and transcript pairs, with instruction "Transcribe the audio."
- Steps: audio, encoder, adapter, audio tokens; frozen LLM predicts transcript; loss against the true transcript; error flows back through the LLM to update only the adapter.
- The only way to lower loss is for the adapter to emit tokens the LLM already understands.
- LLM frozen because learning from noise could damage its language skills. Encoder frozen because it already hears well.

**Stage 2: instruction following about audio**
Tasks beyond transcription:

| Audio | Instruction | Target |
|---|---|---|
| "What is the capital of France?" | Answer the question. | The capital of France is Paris. |
| Angry customer call | What is the speaker's emotion? | The speaker sounds angry. |
| 5-minute meeting | Summarize this meeting. | The team agreed to ... |
| Dog barking | What sound is this? | It is a dog barking. |

The adapter often keeps training (sometimes frozen). The LLM is lightly trained, usually with LoRA, which improves audio reasoning with less risk of forgetting text skills. Some systems unfreeze the encoder in an extra stage.

## Diagram(s)

### Architecture and data shapes
```mermaid
flowchart TD
    A["Speech audio"] --> B["Log-mel spectrogram"]
    B --> C["Audio Encoder<br/>500 x 1280"]
    C --> D["Adapter: group by 4<br/>125 x 5120"]
    D --> E["Linear layers<br/>125 x 4096 audio tokens"]
    E --> F["LLM"]
    T["Text prompt embeddings"] --> F
    F --> G["Text answer"]
```

### Training stages
```mermaid
flowchart LR
    S1["Stage 1<br/>encoder frozen, LLM frozen<br/>train adapter on transcription"] --> S2["Stage 2<br/>instruction tasks on audio<br/>adapter + LoRA on LLM"]
    S2 --> S3["Optional<br/>unfreeze encoder"]
```

## Trade-offs & Pitfalls
Advantages:
- Reuses a strong audio encoder and LLM, training only a small adapter from scratch.
- Cheaper training, since Stage 1 needs far less compute than a speech model from scratch.
- Keeps tone, emotion and background sound.
- One model for many tasks (transcribe, translate, summarize, QA) by changing the instruction.

Disadvantages:
- **Long audio is expensive** — a minute still gives hundreds of tokens and can fill the context window.
- **Limited by the encoder** — details it did not capture (e.g. fine tone) cannot be recovered.
- **Data needs** — Stage 2 needs many audio, instruction and answer examples, which are harder to collect than text.
- **Hallucination** — confident answers unsupported by the audio, especially with noisy audio.
- **Understanding is not speaking** — output is text. Talking back needs an extra speech-generation part (see Spoken Language Models).

## FAQ
- **What is an audio token?** One adapter output vector at LLM embedding size, e.g. 10 s becomes 125 tokens.
- **Adapter = projector?** Yes, also called connector.
- **Why freeze the LLM in Stage 1?** The adapter's random noise could damage the LLM's language skills, and freezing forces the adapter to adapt to the LLM.
- **Can it reply in speech?** No, only text, so a separate text-to-speech part is needed.

## Key Takeaways
- LLMs only read embeddings, so audio must be converted into LLM-compatible vectors rather than into text.
- Pipeline: spectrogram, audio encoder, adapter, LLM.
- The encoder is pretrained (e.g. Whisper), giving 50 vectors per second.
- The adapter fixes size, meaning and length: shorten (group by 4) then project.
- Audio tokens sit between start and end markers in the text embedding sequence.
- Stage 1 trains only the adapter on transcription with frozen encoder and LLM.
- Stage 2 trains instruction following, often adapter plus LoRA on the LLM.
- Limits: long audio, encoder bottleneck, data cost, hallucination, text-only output.
