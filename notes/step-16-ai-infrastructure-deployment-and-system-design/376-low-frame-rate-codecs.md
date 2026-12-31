# Why do low frame-rate codecs make speech LLMs faster?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 14 min read · [Read original](https://outcomeschool.com/blog/low-frame-rate-codecs)

## TL;DR
A speech LLM reads and generates audio tokens made by a neural audio codec. A low frame-rate codec turns each second of speech into far fewer frames and tokens, so the model has fewer generation steps, less attention work and a smaller KV Cache. The cost is lost detail if the frame rate goes too low.

## Key Concepts
- **Speech LLM** — LLM that reads and generates audio tokens (pieces of sound) instead of text tokens. Raw audio (often 24,000 numbers per second) is too long to feed directly.
- **Neural audio codec** — Coder + Decoder. The encoder turns raw audio into tokens, the decoder rebuilds audio from tokens. The speech LLM only sees tokens, so the codec's token count sets the LLM's workload.
- **Frame / frame rate** — a frame is a small time slice of audio. Frame rate is frames per second (Hz).
- **Codebook / RVQ** — Residual Vector Quantization describes each frame with a stack of tokens. The first token is a rough description, each next token fixes what is left over (the residual). Each level picks from its own list (codebook), and the token is the entry's position.
- **Bitrate** — data per second, in kbps.

## How It Works

### Frame rate and token cost
- 75 Hz: each frame is about 13 ms. 12.5 Hz: each frame is 80 ms.
- EnCodec (Meta, 24 kHz) runs at 75 frames/s. Mimi (Kyutai, used in Moshi) runs at 12.5 frames/s, which is 6 times fewer frames.

$$
\text{tokens per second} = \text{frame rate} \times \text{number of codebooks}
$$

| Codec | Frames/s | Codebooks | Tokens/s | Bitrate |
|---|---|---|---|---|
| EnCodec (24 kHz) | 75 | 8 | 600 | 6 kbps |
| Mimi (Moshi) | 12.5 | 8 | 100 | about 1.1 kbps |

- Text is only about 3 to 4 tokens per second (2 to 3 words/s), so even 12.5 Hz audio costs more than text. 75 Hz costs far more.
- Removing codebooks removes voice detail, and codebooks within a frame can be handled by a cheap model, so frame rate is the knob that controls the big model's cost.

### Three gains from fewer frames
1. **Fewer generation steps** — 1 s needs 75 main steps at 75 Hz vs 12.5 at 12.5 Hz. Real-time speech must be generated at least as fast as played, or the voice stutters. Budget per step: about 13 ms at 75 Hz vs 80 ms at 12.5 Hz, which a big model meets far more easily.
2. **Less attention work** — attention grows roughly with the square of length. A 6 times shorter sequence gives about 36 times less attention work. Other layers do fixed work per frame, so they shrink about 6 times.
3. **Less memory, longer conversations** — a smaller KV Cache, and a fixed context covers more audio. 4,096 frames hold about 55 s at 75 Hz but about 5.5 min at 12.5 Hz.

### Worked example: 10-second reply with 8 codebooks
| | 75 Hz | 12.5 Hz |
|---|---|---|
| Frames | 750 | 125 |
| Tokens | 750 x 8 = 6,000 | 125 x 8 = 1,000 |
| Main steps | 750 | 125 |
| Time per step (10,000 ms / steps) | about 13 ms | 80 ms |

Length ratio is 750 / 125 = 6, so attention is roughly 6 x 6 = 36 times smaller. Same words, only the codec changed.

### Handling codebooks inside a frame
Flattening all 8 tokens per frame into one line makes the sequence 8 times longer and loses much of the gain. So Moshi splits the work:
- **Big main model** (Temporal Transformer) steps once per frame, 12.5 times per second, handling meaning and conversation flow.
- **Small helper model** (Depth Transformer) generates the 8 codebook tokens inside each frame one after another. It is cheap, so running it 8 times costs far less than running the big model 8 times.

### Keeping quality high
Each frame must carry more sound: 24,000 / 75 = 320 numbers per frame at 75 Hz vs 24,000 / 12.5 = 1,920 at 12.5 Hz (6 times more). A simple codec would sound muffled or robotic. Mimi uses:
- **Transformer layers** in encoder and decoder, so each frame sees a wider window of context.
- **Meaning in the first codebook** — trained to match WavLM (a speech understanding model), so token 1 carries what is said and the other codebooks carry voice detail.

This gives about 1.1 kbps with clear speech.

## Diagram(s)

### Codec pipeline with split main and helper models
```mermaid
flowchart TD
    A["Raw audio<br/>24,000 numbers per second"] --> B["Encoder"]
    B --> C["Audio tokens<br/>12.5 frames x 8 codebooks"]
    C --> D["Main model<br/>one step per frame"]
    D --> E["Helper model<br/>8 codebook tokens per frame"]
    E --> F["Decoder"]
    F --> G["Raw audio we can hear"]
```

## Trade-offs & Pitfalls
Works well for:
- Real-time voice assistants that must reply quickly and smoothly.
- Long conversations (more minutes per context window).
- Lower GPU memory (small KV Cache).
- Mixing text and speech, since the audio rate is closer to the text rate (Moshi predicts text tokens alongside audio on the same 12.5 Hz timeline).

Fails or costs:
- Very fast sounds blur, since an 80 ms frame can hold several quick sounds.
- Music and complex background audio need more detail than a very low rate gives.
- The codec is harder to design and train because each frame carries so much.
- First audio cannot come out before one full frame is ready, so a longer frame adds a small minimum delay. At 12.5 Hz the frame is 80 ms, but the 80 ms step budget is easy for a large model.

Frame rate is a balance: lower is faster and lighter, but too low loses detail.

## FAQ
- **What is Mimi?** Kyutai's low frame-rate codec in Moshi: 12.5 Hz, 8 codebooks, about 100 tokens/s, about 1.1 kbps, using Transformer layers and a WavLM-matched first codebook.
- **Does lower frame rate hurt quality?** It can: muffled or robotic voice with simple codecs, blurred fast sounds, weak on music.
- **Why not just cut codebooks?** Each removed codebook removes voice detail, and the helper model already makes in-frame codebooks cheap.
- **Does it add delay?** A little (at least one frame), offset by the generous per-step budget.

## Key Takeaways
- Tokens per second = frame rate x codebooks, so lowering frame rate cuts the speech LLM's sequence length directly.
- Mimi at 12.5 Hz makes 100 tokens/s vs EnCodec's 600 tokens/s at 75 Hz.
- Fewer frames give fewer steps, about 36 times less attention for a 6 times shorter sequence, and a smaller KV Cache.
- Per-step time budget grows from about 13 ms to 80 ms, which helps real-time streaming.
- Moshi uses a big Temporal Transformer per frame plus a small Depth Transformer for in-frame codebooks.
- Quality is kept via Transformer layers in the codec and a WavLM-aligned first codebook.
- The trade-off is lost detail for fast sounds and music, plus a minimum one-frame delay.
