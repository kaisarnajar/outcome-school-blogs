# How does a TTS model control emotion, speed, and style from a text prompt?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/tts-emotion-and-style-control)

## TL;DR
A prompt-controlled TTS model takes two texts: the transcript (words to speak) and a description (how to speak). The description is turned into numbers by a text encoder, and the decoder looks at it at every step (cross attention) while predicting audio tokens, which an audio codec turns into sound. It lets one model produce many voices, emotions and speeds without retraining, but it is weak on rare styles and exact control.

## Key Concepts
- **TTS** — Text-to-Speech: written text spoken aloud.
- **Transcript** — the words that must be spoken; spoken out loud.
- **Description (text prompt, style prompt)** — plain-words description of how the voice must sound; never spoken, only shapes the voice.
- **Audio codec** — encodes a tiny slice of sound (much under 1 second) into audio tokens and decodes tokens back to sound.
- **Audio tokens** — small sets of numbers for sound slices; the model predicts them one after another like an LLM predicts text tokens.
- **Text encoder** — turns each description token into numbers capturing meaning (Parler-TTS: Flan-T5, frozen).
- **Decoder** — predicts audio tokens one by one.
- **Cross attention** — while choosing the next token, the decoder looks back at the description numbers and picks the parts that matter now.
- **Embedding layer** — lookup table that turns transcript tokens into numbers.
- **Parler-TTS** — open-source Hugging Face TTS model, based on a paper by Dan Lyth (Stability AI) and Simon King (University of Edinburgh); uses automatic labelling.

## How It Works

### The problem with a fixed-voice TTS
- "I cannot believe we won the match." can be happy and loud, slow and shocked, or soft and whispering: same words, different delivery.
- Older TTS models speak every sentence one fixed way; a different voice needs another model or a small list of fixed speakers.
- Fix: tell the model in plain words, like telling a voice actor: "A young woman speaks very fast in a happy and excited voice."

### The two inputs

| Input | What it decides | Spoken out loud? | Example |
|---|---|---|---|
| Transcript | The words | Yes | "I cannot believe we won." |
| Description | Emotion, speed, style | No | "A man speaks slowly and sadly." |

### How sound becomes tokens
- Many modern TTS models work like LLMs but write sound tokens instead of text tokens.
- Flow: sound wave -> codec encode -> audio tokens (e.g. 412, 87, 903, 15) -> codec decode -> sound almost the same.
- Once sound is tokens, the model can predict them one after another.

### How the model learns what a description means
- Needs many recordings each with a description, but real datasets have recording and transcript, almost never a voice description; hand-writing them for tens of thousands of hours is too slow and costly.
- Automatic labelling (Parler-TTS):
  1. Measure facts with tools: speaking rate (speech sounds per second), pitch (high/low, flat/lively), noise, reverberation (echo), gender and accent.
  2. Turn each number into a word bucket; in the paper, each measurement has 7 buckets with phrases like "very slowly", "fairly slowly", "quite fast", "very fast".
  3. Give the words to an LLM to write a natural sentence. Labels female, fast, high pitch, very clear, close to mic give: "A woman speaks quickly in a high-pitched voice. The recording is very clear and sounds close up."
- Each recording now has sound, transcript and description. Training: given description and transcript, predict the real audio tokens; the model learns "quickly" goes with many sounds per second, "high-pitched" with a high voice.

### How the model reads the description
- Text encoder (Flan-T5, frozen) converts it to numbers. A trained encoder already knows "quickly" and "fast" are near-synonyms, so unseen wording often still works.
- Decoder uses cross attention at every step. For "A man speaks slowly in a sad, low voice", it focuses on "slowly", "sad", "low", steering toward long, low, soft sounds.

### How the model reads the transcript
- Not passed through the text encoder; the embedding layer turns it into numbers placed at the start of the decoder's input, and the decoder continues that sequence with audio tokens.

| Input | Path | How decoder uses it |
|---|---|---|
| Description | Text encoder (Flan-T5) | Looks at it at every step (cross attention) |
| Transcript | Embedding layer | Placed at start of its own sequence |

This separation plus training on real recordings is why it speaks the transcript and not the description.

### Step-by-step generation
Example: transcript "I cannot believe we won.", description "A woman speaks fast in a happy, excited voice."
1. Text encoder turns description into numbers.
2. Embedding layer turns transcript into numbers, placed at start of decoder sequence.
3. Decoder predicts first audio token: transcript says which sound, description says how.
4. Token is appended and the next is predicted; repeat.
5. When all words are spoken, decoder predicts a special stop token.
6. Codec decodes all audio tokens to a sound wave.

### How speed is controlled
- Each audio token is a fixed tiny time slice; token count sets duration. Illustration with 0.01 s per token: fast 1.5 s = 150 tokens, slow 3 s = 300 tokens.
- The model is not given a token count. From training on "very slowly" recordings, it keeps each sound for more tokens, leaves longer pauses, and predicts stop later.
- Speed = how long the model stays on each sound before moving on.

### How emotion is controlled
- Emotion is a mix of small changes: happy (higher pitch, more variation, a bit faster); sad (lower, flatter, slower, softer); angry (louder, sharper, force on some words); whispering (almost no voice, mostly breath).
- No separate emotion switch; patterns are learned from recordings whose descriptions mention the emotion (labels from human listeners, or actor datasets reading lines in a given emotion).
- Same transcript: "cheerful, excited" gives high, lively, quick; "sad, quiet" gives low, slow, soft. Cross attention makes each token come from sounds learned for that emotion.
- Only emotions seen enough in training work; little angry speech means a weak "angry" effect.

### How style is controlled
- Style covers everything else: speaker (gender, age, accent), pitch (deep/high), recording quality (clear/noisy), room (quiet/echoey hall), manner (calm news reader/lively storyteller).
- Works the same way: any quality present in training descriptions can be requested. E.g. "A man with a deep voice speaks in a calm, slow way. The recording is very clear." sets style, speed and quality at once.
- Parler-TTS lets the description name a training speaker ("Jon speaks calmly") for more consistent voice across runs.
- Newer LLM-based TTS models accept an "instructions" field ("Speak like a friendly customer support agent"), usually placed in the same sequence as the transcript; the idea is the same, it guides every audio token.

## Diagram(s)

### Generation flow
```mermaid
flowchart TD
    A["Description: A woman speaks fast, happy, excited"] --> B["Text encoder (Flan-T5)"]
    C["Transcript: I cannot believe we won."] --> D["Embedding layer"]
    B --> E["Description as numbers"]
    D --> F["Start of decoder sequence"]
    E -->|"cross attention at every step"| G["Decoder<br/>predicts audio token 1, 2, 3 ... stop"]
    F --> G
    G --> H["Audio tokens"]
    H --> I["Audio codec (decode)"]
    I --> J["Happy, fast, female voice saying the transcript"]
```

### Training data creation (automatic labelling)
```mermaid
flowchart LR
    A["Recording + transcript"] --> B["Measure rate, pitch, noise,<br/>reverb, gender, accent"]
    B --> C["Map numbers to 7 word buckets"]
    C --> D["LLM writes natural description"]
    D --> E["Training triple:<br/>sound, transcript, description"]
```

## Trade-offs & Pitfalls
Works well:
- Broad requests: "fast", "slow", "high pitch", "clear recording", "noisy".
- Many different voices without recording a new speaker each time.
- Audiobooks, games, assistants where tone changes line to line.

Fails:
- **Rare requests** ("sarcastic", "speaks like a pirate") are ignored or only partly followed.
- **Exact control** ("exactly 150 words per minute") fails because the model learned buckets, not numbers; many products offer a separate speed setting outside the prompt.
- **Mixed signals** (sad transcript, happy description) sound unnatural.
- **Same prompt, different voice** each run due to randomness in token choice; naming a known speaker helps.
- **Control inside a sentence** ("whisper only the last word") is hard with one description per sentence.
- For exact pause, speed and pitch control, the blog points to SSML (separate blog); for tone matching in agents, see the voice agent emotion blog.

## FAQ
- **Does the model speak the description?** No; it goes through the text encoder and is attended to via cross attention, while the transcript starts the decoder sequence.
- **Can a prompt set exact speed?** No; buckets like "fast", not numbers; use a separate speed setting.
- **Why a slightly different voice each time?** Randomness in token choice; name a known speaker like "Jon speaks calmly".
- **Can it follow unseen words?** Often yes, since the text encoder knows synonyms; rare styles still fail.

## Key Takeaways
- A TTS model takes a transcript (spoken) and a description (not spoken) that only shapes the voice.
- An audio codec turns sound into tokens, so TTS can predict sound tokens like an LLM predicts text.
- Descriptions are created automatically: measure rate, pitch, noise, reverb, gender, accent, bucket them, and let an LLM write a sentence.
- A frozen text encoder (Flan-T5) turns the description into numbers; the decoder reads them via cross attention at every step.
- The transcript goes through an embedding layer to the start of the decoder sequence; this separation keeps the description from being spoken.
- Speed is how many audio tokens the model spends per sound; emotion and style are patterns learned from training descriptions.
- It fails on rare styles, exact numeric control, mismatched text and description, and mid-sentence changes.
- Voice varies per run; naming a known speaker improves consistency.
