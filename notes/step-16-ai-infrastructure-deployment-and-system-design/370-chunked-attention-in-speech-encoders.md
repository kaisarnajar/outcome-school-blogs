# How does chunked attention make a speech encoder stream?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 19 min read · [Read original](https://outcomeschool.com/blog/chunked-attention-in-speech-encoders)

## TL;DR
Chunked attention cuts incoming audio frames into small fixed-size chunks; each chunk attends only to itself and earlier chunks. The encoder can then work while the person is still speaking, waiting for one chunk instead of the full audio. It sits between full attention (accurate, no streaming) and causal attention (streams, less accurate). Caching, a limited left context, causal convolution, and dynamic chunk training make it practical.

## Key Concepts
- **Speech encoder** — the part of an ASR model that turns audio into numbers capturing what was said; the decoder then writes the text.
- **Frame** — a small time slice of audio turned into numbers (e.g. 10 ms). Encoders often merge 4 frames into one 40 ms frame, so 1 s = 25 frames.
- **Full attention** — every frame sees all past and future frames. Accurate, but must wait for the entire audio.
- **Streaming** — processing audio piece by piece as it arrives, with no wait for the full audio.
- **Causal attention** — each frame sees only itself and earlier frames.
- **Chunked attention** — frames see their whole own chunk plus all earlier chunks, never later chunks.
- **Attention mask** — table of 1 (can look) and 0 (blocked); blocked pairs get a very large negative score, so their importance becomes zero.
- **Cache** — saved keys and values of past chunks, so they are never recomputed.
- **Left context** — limited look-back window of past chunks.
- **Right context** — a few extra frames from the next chunk that the current chunk may see.
- **Causal convolution** — convolution looking only at the current and left frames.
- **Dynamic chunk training** — random chunk size per training batch (from the U2 model in WeNet).

## How It Works

### Speech encoder and attention
- ASR = encoder (understands audio) + decoder (writes text). The TDT decoder is covered in a separate blog.
- A 40 ms frame means little alone; the "c" in "cat" makes sense only after hearing "a" and "t". Self-attention lets each frame weigh other frames and mix in their information.
- Transformer and Conformer encoders stack many self-attention layers.

### Why full attention cannot stream
- Frame 10 looking at frame 500 requires frame 500 to exist, so the model waits until speech ends (8 s of speech means an 8 s wait). Fine for recorded meetings, not for live captions or voice assistants.
- Re-running full attention on all audio so far every half second fails: work keeps growing (old audio recomputed) and old outputs keep changing as they see new future frames.

### Approach 1: Causal attention
- Each frame sees itself and the past only. Lower-triangular mask. Streams, since no future is needed.
- Problem 1: accuracy. Speech needs a bit of future, so zero future gives more mistakes.
- Problem 2: it runs once per 40 ms frame (25 small runs per second); GPUs are much faster on many frames in one run.

### Approach 2: Chunked attention
- Example: 6 frames, chunk size 2 gives Chunk A (f1, f2), B (f3, f4), C (f5, f6). Mask rows: f1, f2 see f1-f2; f3, f4 see f1-f4; f5, f6 see f1-f6.
- f3 sees f4 (same chunk), so each frame gets a little future; f3 cannot see f5 or f6, so future is limited to the end of its chunk.
- The last frame of a chunk (f4) still sees no future; frames late in a chunk get less help than early ones (fixed by right context).
- Loop: collect one full chunk, run encoder (also looking at past chunks), send output to the decoder, repeat. Waits for one chunk only, and processes a chunk in one run, using hardware better.

### How the mask creates chunks
- Only the mask changes; same layers and weights.
- Code: `chunk_end = (i // chunk_size + 1) * chunk_size`; frame `i` can see frames `0` to `chunk_end - 1` (capped at `num_frames`). `i // chunk_size` is the chunk number counted from 0 (f3 is index 2, chunk 1 = Chunk B).
- `chunk_size = 1` gives causal attention; `chunk_size = full length` gives full attention. Both are extremes of chunked attention.

### Caching past chunks
- Past chunks never see new chunks (their mask rows are 0 for future chunks), so their outputs never change. Compute each chunk once.
- Each frame makes a query (what I look for), key (what info I have), and value (the info). New frames need only past keys and values.
- Per layer, save keys and values. New chunk: compute K/V for the new chunk only, join with saved K/V, attend to all, then save the new K/V. Same idea as the LLM KV cache; work per chunk stays small.

### Limiting the left context
- The cache grows without bound (10 min of speech means 10 min of look-back). Fix: keep only a left context, e.g. 4 chunks; drop older entries (like Sliding Window Attention).
- Small example, 4 chunks of 1 frame, left context 1: c1 sees c1; c2 sees c1-c2; c3 sees c2-c3 (not c1); c4 sees c3-c4.
- Memory and work per chunk stay fixed however long the person speaks. A few seconds of left context usually keeps accuracy close to the full past.

### The convolution problem in Conformer
- Conformer = self-attention + convolution in each layer. A normal convolution looks right as well, possibly into the next chunk, so the chunk mask alone does not give streaming.
- Fix: causal convolution (current and left frames only), plus a small convolution cache holding the last few frames of the previous chunk. Then attention and convolution both respect chunk boundaries.

### Dynamic chunk training
- Train with the same mask used at inference; training with full attention then running chunked drops accuracy a lot.
- Fixed chunk size problem: trained on 16 frames works best at 16; switching to 4 for lower delay hurts, often requiring a new model.
- Dynamic chunk training (U2 / WeNet): random chunk size per batch, sometimes small, sometimes large, sometimes the full audio. Pick the size at run time:
  - small chunk: fast text;
  - larger chunk: better accuracy, slightly more wait;
  - full attention: complete recorded files.
- One model serves both streaming and non-streaming.

### Choosing the chunk size
- With 40 ms frames: 4 frames = 160 ms; 16 frames = 640 ms. Chunking adds a delay of up to one chunk length (the first frame waits longest), plus compute time.

| Property | Small chunk | Large chunk |
|---|---|---|
| Delay before text appears | Low | High |
| Future each frame sees | Very little | More |
| Accuracy | Lower | Higher |
| Runs per second | Many | Few |
| Good for | Voice assistants, live captions | Near-live transcription |

- Right context: a few extra frames from the next chunk give more future without enlarging the chunk and help the last frames of a chunk. Cost: a small extra delay.

## Diagram(s)

### Mask patterns for 6 frames
```mermaid
flowchart LR
    A["Full attention<br/>sees all frames<br/>no streaming"] --> B["Chunked attention<br/>own chunk plus past chunks<br/>chunk size 2"]
    B --> C["Causal attention<br/>self plus past only<br/>chunk size 1"]
```

### Streaming loop with cache
```mermaid
flowchart TD
    A["Audio keeps arriving"] --> B["Collect one full chunk of frames"]
    B --> C["Compute keys and values for new chunk only"]
    C --> D["Join with cached keys and values<br/>limited to left context"]
    D --> E["New chunk attends to all of them"]
    E --> F["Send output to decoder"]
    E --> G["Save new keys and values in cache"]
    F --> B
    G --> B
```

## Trade-offs & Pitfalls
- Causal attention: no future, lower accuracy, many small runs.
- Larger chunks: better accuracy but higher delay (up to one chunk plus compute).
- The chunk mask alone does not stream a Conformer; convolution must be causal.
- Training without the streaming mask, or with one fixed chunk size, hurts accuracy at other sizes.
- An unbounded cache grows memory and time; limit the left context.
- The last frames of a chunk still see no future unless right context is added (at extra delay).

## FAQ
- **Needs a new architecture?** No; only the mask changes (plus causal convolution for Conformer).
- **Chunked vs causal?** Causal is chunked with chunk size 1; chunked also sees later frames in its own chunk and processes a whole chunk per run.
- **One encoder for streaming and non-streaming?** Yes, via dynamic chunk training.
- **Right context?** Extra frames from the next chunk; more future, small extra delay.

## Key Takeaways
- Full attention cannot stream because it needs future frames; causal streams but loses accuracy and runs once per frame.
- Chunked attention gives each frame its own chunk plus all past chunks, with delay of about one chunk.
- It is implemented purely as an attention mask; chunk size 1 is causal and full length is full attention.
- Caching keys and values of past chunks avoids recomputation, as in an LLM KV cache.
- A limited left context keeps memory and per-chunk work constant for endless streams.
- Conformer needs causal convolution (with a small convolution cache) to truly stream.
- Dynamic chunk training lets one model run at many chunk sizes, trading delay for accuracy at run time.
- Small chunks suit voice assistants and live captions; large chunks suit near-live transcription.
