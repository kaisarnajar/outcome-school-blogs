# How do you fine-tune a TTS model on a new voice?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/tts-voice-fine-tuning)

## TL;DR
Take a pretrained TTS model that already knows how to speak and keep training it on clean recordings of one new speaker with exact transcripts. It then speaks any text in that voice. It needs minutes to hours of audio instead of thousands because only the "who sounds like this" part is new.

## Key Concepts
- **Fine-tuning a TTS voice** — continue training a trained TTS model on one new speaker (example: brand speaker "Riya").
- **Speaker embedding** — list of numbers representing one voice.
- **Freezing** — keeping parameters fixed.
- **Catastrophic forgetting** — model forgets prior knowledge.
- **LoRA (Low-Rank Adaptation)** — frozen original weights plus small trainable matrices.
- **Checkpoint** — saved copy of the model at a step. **Overfitting** — memorizing training clips.
- **Zero-shot voice cloning** — speak in a voice from a short reference clip, no training.

## How It Works
### Why pretrained
A TTS model learns (1) how to speak a language (sounds, pauses, question rise, durations), which needs thousands of hours from many speakers, and (2) how one person sounds (pitch, texture, style), which is much smaller. A pretrained model has part 1, so fine-tuning needs only a few minutes to a few hours; more clean audio gives better results.

### Step 1: Collect recordings
The voice is rarely better than its recordings (noise gets copied). Requirements:
- One speaker only; quiet room (no fan, traffic, echo).
- Same microphone and setup across sessions; consistent speaking style (else the output swings between styles).
- Uncompressed WAV, not MP3.
- Varied script: many sounds, numbers, questions, short and long sentences.
- Clear consent of the speaker.

### Step 2: Prepare the dataset
1. Cut into clips of about 2-15 s at natural pauses.
2. Convert to the base model's format (e.g. 22,050 Hz mono; sample rate = samples per second, mono = one channel).
3. Trim leading/trailing silence, normalize loudness.
4. Write exact transcripts; numbers as spoken words ("twenty five" not "25"). A mismatch teaches a wrong text-sound link. Speed up by transcribing with Whisper (`whisper.load_model("small")`, `model.transcribe(path)["text"]`) then human-correct every line, since one wrong word teaches a wrong sound.
5. Metadata file, LJSpeech style, one line per clip: `riya_0001|Good morning, and welcome to our store.`

### Step 3: Choose the base model
- Language already supported well (small data teaches a voice, not usually a language; Hindi voice needs a Hindi-capable base).
- Multi-speaker training (adapts more easily).
- License allows fine-tuning and your use.
- Ships training code.

### Step 4: Decide what to train
| Option | Trained | Data | GPU memory | Forgetting risk |
|---|---|---|---|---|
| Full fine-tuning | All parameters | More | High | Higher |
| Partial fine-tuning | Some layers (e.g. decoder) and speaker embedding | Less | Medium | Lower |
| LoRA | Small added matrices | Less | Low | Lower |

Partial: freeze most, add a new speaker embedding for Riya. LoRA: cheap, tiny to store; one base model with a swappable LoRA file per voice.

### Step 5: Run the training
Loop per batch: forward with text and speaker, compute loss versus real audio features, `loss.backward()`, `optimizer.step()`, `optimizer.zero_grad()`, and save a checkpoint every 500 steps.
- Pretrained model loaded, new speaker added, everything frozen except decoder and speaker embedding (Option 2).
- AdamW optimizer; small learning rate 1e-5 (0.00001) for gentle changes so existing knowledge is not destroyed.
- Loss compares mel spectrograms (frequency strength over time) or audio tokens, depending on model.
- Checkpoints are needed because small datasets overfit (good on seen sentences, robotic or broken on new). Step count is decided by testing checkpoints, not guessed.

### Step 6: Evaluate
Loss alone is insufficient; generate held-out test sentences and check:
- **Speaker similarity** — speaker verification model embeds real and generated audio; closer embeddings means more like Riya.
- **Word Error Rate (WER)** — transcribe generated audio with STT and compare with input text; lower is better.
- **Mean Opinion Score (MOS)** — human ratings, commonly 1-5, averaged.
Test several checkpoints and keep the best.

### Fine-tuning vs zero-shot cloning
| Point | Fine-tuning | Zero-shot cloning |
|---|---|---|
| Audio | Minutes to hours | A few seconds |
| Training | Yes | No |
| Setup time | Hours to days | Seconds |
| Voice detail | Usually higher | Usually lower |
| Best for | Fixed brand or product voice | Quick tests, many voices |

## Diagram(s)
### Fine-tuning pipeline
```mermaid
flowchart TD
A["1. Record the voice"] --> B["2. Clips and exact transcripts"]
B --> C["3. Pick pretrained base model"]
C --> D["4. Choose what to train<br/>full, partial, or LoRA"]
D --> E["5. Train and save checkpoints"]
E --> F["6. Test: similarity, WER, MOS"]
F --> G["Keep best checkpoint"]
```

## Trade-offs & Pitfalls
- Noisy recordings: every output carries the hiss or echo.
- Wrong transcripts: skipped or repeated words.
- Sample rate mismatch: too fast, too high-pitched, or muffled voice.
- Learning rate too high: forgets how to speak clearly, output can turn to noise.
- Training too long: overfitting, broken on new sentences.
- Too little script variety: unseen sounds come out wrong.
- Fine-tuning rarely teaches a new language.

## Key Takeaways
- Fine-tuning reuses a pretrained model's language ability and only teaches the new voice.
- Data quality (clean, single speaker, WAV, exact transcripts) decides output quality.
- Match the base model's sample rate and format; write numbers as words.
- Choose full, partial (speaker embedding plus decoder), or LoRA by data and GPU budget.
- Use a small learning rate and save checkpoints to avoid forgetting and overfitting.
- Evaluate with speaker similarity, WER, and MOS on unseen text.
- Fine-tune for a fixed brand voice; use zero-shot cloning for quick tests or many voices.
- Always get the speaker's consent.
