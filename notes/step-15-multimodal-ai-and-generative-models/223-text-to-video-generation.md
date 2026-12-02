# How does text-to-video generation work?

> **Step 15: Multimodal AI and Generative Models** · ⏱️ 17 min read · [Read original](https://outcomeschool.com/blog/text-to-video-generation)

## TL;DR
Text-to-video generation creates a short clip from a sentence. A text encoder turns the prompt into meaning embeddings, a denoiser (usually a Diffusion Transformer) cleans random noise step by step in a small compressed latent space guided by the text, and a video decoder expands the clean latent into real frames. Attention over spacetime patches keeps frames consistent. Examples: OpenAI Sora and the open model Wan.

## Key Concepts
- **Frame / pixel** — a video is frames shown fast (24 per second feels smooth); each pixel has 3 numbers (R, G, B).
- **Text encoder** — turns the sentence into an embedding carrying its meaning (CLIP, T5, increasingly LLMs).
- **Video autoencoder** — encoder squeezes video to a latent; decoder expands it back.
- **Latent / latent space** — small compressed form where generation happens.
- **Diffusion** — model learns to remove noise step by step until clean data appears.
- **Classifier-free guidance** — two predictions per step (with and without text), push toward the text.
- **Flow matching** — related method learning a straighter path from noise to video, so fewer steps.
- **Patch** — small cube of the latent video covering a little area and a little time.
- **DiT (Diffusion Transformer)** — diffusion model whose denoiser is a Transformer; popularized for video by Sora.
- **Re-captioning** — an AI model writes detailed captions for training videos.

## How It Works

### What a video is to a computer
- Video = Frames x Height x Width x Colors. Example: 5 s at 24 fps = 120 frames; at 1280 x 720 x 3: $120 \times 1280 \times 720 \times 3 = 331{,}776{,}000$ numbers (over 330 million). The model must produce all of them correctly.

### Why video is harder than images
- Far more data and compute.
- Consistency over time (same dog in frame 1 and 100; no color change or fifth leg).
- Real motion (waves flow, balls fall down).
- Less training data: good videos with good descriptions are scarcer than image-caption pairs.

### The pipeline
Prompt, then Text Encoder, then Denoiser (many steps, starting from random noise in latent space), then Video Decoder, then final video.

### Part 1: Understanding the text
- Text encoder maps the sentence to an embedding; "a dog running on a beach" and "a puppy jogging on the sand" give similar numbers.
- Many systems rewrite short prompts into detailed ones ("A golden retriever with wet fur running along a sandy beach, waves in the background, warm sunset light"), giving the model more to work with.

### Part 2: Latent space
- Raw pixels are too slow and expensive. The autoencoder is like summarizing a book into short notes from which the story can be rebuilt.
- Example: 120 x 1280 x 720 x 3 becomes 30 x 160 x 90 x 16. Each 8 x 8 pixel block becomes one point, about every 4 frames one time step, 16 numbers per point: about 331M to about 7M numbers, nearly 48x smaller (illustrative, varies by model).
- Generation happens in latent space (much cheaper); the decoder is used only at the end.

### Part 3: Diffusion
- Training view: add noise to a clean video until it is pure static; learn to undo it. Classic diffusion predicts the noise that was added.
- Generation: start from pure noise and clean it repeatedly into a new video.
- Text guidance: at every step the denoiser sees the noisy latent and the sentence meaning, and removes noise in the direction that matches the sentence (dog and beach emerge, not a car on a road).
- Classifier-free guidance makes the video follow the prompt more strongly.
- Flow matching: same idea, straighter path, usually fewer steps.

### Part 4: Temporal consistency
- Generating frames separately causes flicker (golden dog, then brown dog, then different facing) because frames do not know each other.
- Fix: cut the latent into spacetime patches (like cubes of a bread loaf) and use a Transformer (DiT) with attention: every patch looks at every other patch, and at the text words (cross attention), so an ear in frame 50 matches frames 10 and 90.
- Options:
  - Full spacetime attention — all patches across all frames; best consistency, very costly.
  - Separate space and time attention — first within the same frame, then same position across frames; cheaper, slightly weaker.
- All frames are cleaned together, so the clip is planned as one piece, giving smooth motion.

### Part 5: Decoding
- Decoder expands the clean latent to full-size frames with real pixels, then a video file. Often followed by upscaling; some newer models also generate sound.

### Training
- Data: a very large number of clips with text descriptions.
1. Take a real video and its description.
2. Encode the video to a latent.
3. Add a random amount of noise.
4. Denoiser predicts how to clean it given the description (noise for classic diffusion; direction from noise to clean video for flow matching, as in Wan).
5. Compare with the correct answer and update parameters slightly.
6. Repeat millions of times.
- Re-captioning fixes poor descriptions.
- Curriculum: images first, then short low-resolution videos, then longer and sharper ones, for stability.

### Code (diffusers, Wan)
```python
pipe = DiffusionPipeline.from_pretrained(
    "Wan-AI/Wan2.1-T2V-1.3B-Diffusers", torch_dtype=torch.bfloat16)
pipe.to("cuda")
frames = pipe(prompt="A golden retriever running on a beach at sunset",
              num_frames=81, num_inference_steps=30,
              guidance_scale=5.0).frames[0]
export_to_video(frames, "dog.mp4", fps=16)
```
- Pipeline bundles text encoder, denoiser and video autoencoder; `cuda` because it needs heavy compute.
- `num_frames` = length; `num_inference_steps` = cleaning steps (more = usually better quality, slower); `guidance_scale` = classifier-free guidance strength (higher = follows prompt more strictly).
- Model names and best settings change; check the model page.

## Diagram(s)

### End-to-end generation pipeline
```mermaid
flowchart TD
    P["Prompt"] --> TE["Text Encoder<br/>(CLIP, T5, LLM)"]
    TE --> D["Denoiser: Diffusion Transformer<br/>many cleaning steps"]
    N["Random noise in latent space"] --> D
    D --> L["Clean latent video"]
    L --> VD["Video Decoder"]
    VD --> F["Real frames"]
    F --> V["Final video"]
```

### Training loop
```mermaid
flowchart LR
    A["Real video + caption"] --> B["Encoder to latent"]
    B --> C["Add random noise"]
    C --> D["Denoiser predicts cleaning<br/>given caption"]
    D --> E["Compare with correct answer"]
    E --> F["Update parameters"]
    F --> A
```

## Trade-offs & Pitfalls
- Works well: short clips (seconds to a few tens of seconds), nature scenes, landscapes, slow camera moves, concept videos, ads, storyboards, animation or cinematic styles.
- Fails at:
  - Physics (glass breaking oddly, walking through a chair).
  - Hands, fingers and small text.
  - Long videos (characters drift).
  - Counting and exact actions ("exactly three birds flying left").
  - High cost: powerful GPUs and long time.
- Full spacetime attention costs more compute; split attention is cheaper but weaker.
- More steps improve quality but cost time; flow matching needs fewer.

## Key Takeaways
- A 5 s, 720p clip is over 330 million numbers, so generation happens in a compressed latent (about 48x smaller in the example).
- Pipeline: text encoder, denoiser over noise guided by the text, video decoder.
- Diffusion learns to remove noise step by step; flow matching learns a straighter path with fewer steps.
- Text embeddings guide each step; classifier-free guidance strengthens prompt adherence.
- Spacetime patches plus Transformer attention (DiT, popularized by Sora) keep frames consistent.
- Training uses video-caption pairs, re-captioning, and an easy-to-hard curriculum.
- Limits: physics, hands and text, long videos, counting, and heavy compute.
