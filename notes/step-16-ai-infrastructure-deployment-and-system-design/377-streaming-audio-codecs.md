# How does a streaming codec decode audio with low latency?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/streaming-audio-codecs)

## TL;DR
A streaming codec decoder turns each frame of tokens into sound as soon as it arrives, using only the past. Causal layers never look ahead, small buffers carry state between frames, and the overlapping tail of upsampling is held back until completed. Output equals non-streaming decoding of the same causal model, just earlier.

## Key Concepts
- **Neural audio codec** — encoder squeezes sound into **tokens**; decoder turns tokens back to sound. Sound = **samples** (24 kHz = 24,000 per second). Several **codebooks** (fixed lists of learned sound patterns), each adding detail.
- **Streaming codec** — encodes/decodes piece by piece while audio still arrives. Examples: SoundStream, EnCodec (streaming mode), Mimi (used in Kyutai's Moshi).
- **Latency** — time from a token reaching the decoder to its sound leaving the speaker.
- **Causal convolution** — window uses only current and past positions.
- **Streaming state** — buffer of the last few inputs per layer.
- **Transposed convolution / upsampling** — stretches few frames into many samples.
- **KV cache** — stored keys and values of past frames for causal attention.

## How It Works

### Three approaches
1. **Whole clip at once** — good quality (sees before and after), but nothing plays until the last token (5 s reply = wait for all of it).
2. **Chunks with look-ahead** — e.g. 1 s chunks plus extra from the next chunk, blend overlapping edges (non-streaming 48 kHz EnCodec: 1 s chunks, 10 ms overlap). Delay still at least a chunk; smaller chunks make joins audible.
3. **Frame by frame, past only** — frame 10 needs only frames 1 to 10; play immediately. Needs a codec built and trained this way, with: causal convolutions, a streaming state, careful overlap handling (plus causal Transformers in some).

### Causal convolutions
- Window of 3: normal uses t-1, t, t+1; causal uses t-2, t-1, t.
- Implemented by padding zeros on the left only (normal pads both sides).
- All layers causal means whole decoder causal: sound at t depends on tokens up to t.

### Streaming state
- Each conv layer keeps the last (window-1) inputs. Window 3 keeps 2 values.
- Call 1: buffer [0 0] (the left padding), input a b c d, sees 0 0 a b c d, buffer becomes c d. Call 2: buffer c d + e f g h, sees c d e f g h, buffer g h.
- Output identical to processing a b c d e f g h in one go; streaming changes when, not what.
- Tiny memory and time cost; no re-decoding the past.

### Upsampling: holding back the overlapping tail
- SoundStream/EnCodec at 24 kHz: 75 frames/s, 320 samples per frame. Mimi: 12.5 frames/s, 1,920 samples per frame.
- Transposed convolution spreads each input over several outputs and steps forward; spreads overlap and add.
- Example: spread 4, step 2: positions 3 and 4 get contributions from both x1 and x2 (p3+q1, p4+q2). Playing them early after x1 gives a click at frame boundaries.
- Fix: output only completed positions (p1 p2), save unfinished tail (p3 p4); when x2 arrives add the tail to q1 q2, output, save new tail (q3 q4). Few samples of extra delay.

### Transformers inside the codec
- Mimi adds small Transformer layers near the token boundary (encoder end, decoder start) for quality.
- Uses causal attention (self and past only) with a KV cache (attention analog of streaming state).
- Look-back limited to 250 past frames, so memory does not grow in long conversations.

### Decoding one frame (Mimi, 80 ms frames)
1. Tokens for the frame arrive.
2. Codebook lookups sum into one vector.
3. Causal Transformer layers use the KV cache.
4. Causal convs join buffers, compute, update buffers.
5. Transposed convs upsample, add previous held-back tail, output completed samples, save new tail.
6. 1,920 samples (80 ms at 24 kHz) go to the speaker.

## Diagram

### One frame through the decoder
```mermaid
flowchart TD
    A["Tokens for frame N"] --> B["Codebook lookup<br/>one vector"]
    B --> C["Causal attention + KV cache"]
    C --> D["Causal convolutions + buffers"]
    D --> E["Transposed convolutions<br/>+ held-back tail"]
    E --> F["80 ms of sound"]
    F --> G["Speaker"]
```

## Trade-offs & Pitfalls

### Sources of latency
- **Frame size** (usually biggest): a full frame must be heard before tokens exist on the encoder side.
- **Compute time**: and the decoder must run faster than a frame's duration to keep up.
- **Held-back tails**: a few samples.

| Codec | Sample rate | Frames/s | One frame |
|---|---|---|---|
| SoundStream | 24 kHz | 75 | about 13.3 ms |
| EnCodec (streaming) | 24 kHz | 75 | about 13.3 ms |
| Mimi | 24 kHz | 12.5 | 80 ms |

- Small frames start earlier; Mimi's larger frames arrive later but give far fewer token frames per second (12.5 vs 75), helping a voice model that generates tokens one step at a time.
- Causality costs quality: at the same bitrate a causal codec often sounds slightly worse than non-causal; accepted for near-immediate playback.

## FAQ
- Worse than non-streaming? Often slightly, due to no future context.
- Does frame-by-frame change audio? No, same output as whole clip for the same causal model.
- Memory? Tiny conv buffers; Mimi KV cache bounded by 250-frame window.

## Key Takeaways
- Streaming decoding needs causality end to end: no layer may look at the future.
- Causal convolution = left-only padding; the streaming state buffers the last few inputs.
- With state, frame-by-frame output equals whole-clip output.
- Transposed convolution overlaps cause clicks unless the unfinished tail is held back and added to the next frame.
- Causal attention uses a KV cache with a bounded window (Mimi: 250 frames).
- Latency = frame size + compute time + held tails; frame size dominates.
- Trade-off: slightly lower quality at the same bitrate for much lower latency.
