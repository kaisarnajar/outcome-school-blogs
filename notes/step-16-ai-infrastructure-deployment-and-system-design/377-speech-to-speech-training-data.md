# How do you build training data for a speech-to-speech model?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 15 min read · [Read original](https://outcomeschool.com/blog/speech-to-speech-training-data)

## TL;DR
Speech-to-speech training data is spoken questions paired with spoken answers. Most is synthetic: take written conversations, rewrite them in a spoken style with an LLM, synthesize audio with TTS, filter with ASR/WER checks, and augment with noise. Real two-channel recordings are then mixed in to teach natural turn-taking.

## Key Concepts
- **Speech-to-speech model** — listens to our voice and replies in its own voice in one model, instead of the cascade speech-to-text, text LLM, text-to-speech. Often faster, hears tone, some handle interruptions.
- **Training example** — user audio + assistant audio, usually with text of both sides (like subtitles), sometimes word-level timestamps (e.g. "sleep" 1.2 s to 1.5 s). Audio is later converted to audio tokens.
- **Synthetic data** — computer-generated, not recorded from real people.
- **Backchannels** — "yeah", "uh-huh" while the other speaks.
- **Full-duplex model** — listens and speaks at once, like a phone call.
- **Speaker diarization** — figures out who spoke when to split a mixed track.

## How It Works

### Why data is hard to get
- Text LLMs have abundant written Q&A; here we need audio of a user asking then a helpful assistant answering.
- Podcasts/videos: lots of speech but not Q&A; teach what speech sounds like, not how to answer (Moshi first learned from about 7 million hours of mostly English audio).
- Phone calls: real, but limited and rarely helpful, correct answers.
- Hiring people to record 100,000 conversations: slow and costly.
- So teams build data from existing text.

### Step 1: Written conversations
- Reuse instruction/answer collections made for text LLMs. Example: LLaMA-Omni's InstructS2S-200K (200,000 examples): about 50,000 instructions from Alpaca plus about 150,000 from UltraChat, rewritten then spoken.

### Step 2: Rewrite for speaking
- Written text has lists, bold, tables, code, links, long numbers, overly long answers; a voice would read "star star" or spell out a URL.
- Use a text LLM to rewrite both sides in a spoken style (friendly, short, no lists/symbols/links). Or have it write fresh short spoken answers (what LLaMA-Omni did).
- Make user side natural ("Hmm, so, I am not sleeping well, any tips?").
- Drop requests that make no sense by voice ("Fix the bug in this code", "Make a table").

### Step 3: Text to speech
- User side: many voices (male/female, age, accents) since real users vary.
- Assistant side: usually one fixed voice, so it always sounds the same.
- InstructS2S-200K: instructions in a random male or female voice, all responses in one standard voice.

### Step 4: Check the audio
- TTS can skip or repeat words, mispronounce, add noise; training on it teaches the errors.
- Transcribe with ASR and compare with the TTS input; compute WER. Example: "keep your phone for about an hour hour" vs 8-word original: 1 missing + 1 extra = 2/8 = 25%, reject or regenerate.
- Keep clips with very low WER, not necessarily zero (ASR also errs). J-Moshi generated 10 versions per conversation and kept the lowest WER.
- Extra checks: length vs text, long silence, volume.

### Step 5: Noise and variety (augmentation)
- TTS is clean; real users are noisy. Augment user audio with background noise, room echo, phone quality, speed/pitch changes.
- Keep assistant audio clean so it learns clear speech.

### Step 6: Real conversations for turn-taking
- Real talk has interruptions, backchannels, pauses, overlap. Full-duplex models need real two-person recordings, ideally with one separate channel per speaker.
- Moshi: about 2,000 hours of Fisher phone conversations (separate channels), plus about 20,000 hours of synthetic conversations from Kyutai's TTS (trained on about 170 hours of self-recorded conversations), producing both sides on separate channels. Fisher calls are casual chats between strangers, not helpful assistant Q&A.
- Mixed single-track recordings need diarization; overlapping speech is still hard to separate.

### Mixing synthetic and real

| Property | Synthetic (text + TTS) | Real recordings |
|---|---|---|
| Amount | As much as wanted | Limited |
| Cost | Low | High |
| Helpful answers | Yes | Rarely |
| Natural timing | Usually weak | Strong |
| Interruptions | Usually missing | Present |
| Voice variety | Depends on TTS voices | Real variety |
| Teaches | What to say | How and when to say it |

## Diagram

### Synthetic data pipeline
```mermaid
flowchart TD
    A["Written conversations<br/>Alpaca, UltraChat"] --> B["LLM rewrite in spoken style"]
    B --> C["Filter unsuitable requests"]
    C --> D["TTS: varied user voices<br/>fixed assistant voice"]
    D --> E["ASR check: WER filter"]
    E --> F["Augment user audio<br/>noise, echo, phone, speed"]
    F --> G["Synthetic data"]
    H["Real two-channel recordings"] --> I["Mixed training set"]
    G --> I
```

## Trade-offs & Pitfalls
- Raw written text read by TTS sounds wrong; always rewrite.
- Unchecked TTS output teaches TTS mistakes.
- Only clean audio fails on real noisy users.
- Synthetic data alone lacks timing and interruptions; real data alone is too small and lacks helpful answers.
- Diarization cannot fully separate overlapping speech.

## FAQ
- Why text next to audio? Subtitles linking sounds to words; timestamps allow word-level alignment.
- Why one assistant voice? Consistent identity; clean audio teaches clear speech; user voices vary for robustness.
- Need WER zero? No, very low is enough; best-of-several generation helps.
- Podcasts usable? Only for general speech, not answering.

## Key Takeaways
- Aligned spoken Q&A is scarce, so most data is synthesized from text.
- Pipeline: written text, spoken-style rewrite, TTS, ASR/WER filtering, augmentation.
- Vary user voices and noise; keep assistant voice fixed and clean.
- WER check filters broken clips; keep very low, not necessarily zero.
- Real separate-channel conversations teach interruptions, backchannels, overlap.
- Synthetic teaches what to say; real teaches how and when to say it; mix both.
