# How does an ASR model produce partial and final transcripts?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 15 min read · [Read original](https://outcomeschool.com/blog/partial-and-final-transcripts)

## TL;DR
A streaming ASR model receives audio in small chunks and quickly emits partial transcripts, its current best guess, which can change as more audio arrives. When endpointing decides a segment of speech is complete, the model finalizes it, often after a second pass and formatting, and the final transcript never changes. Applications show partials for speed and act on finals for correctness; settings trade speed against accuracy.

## Key Concepts
- **ASR** — Automatic Speech Recognition: spoken audio to text (the transcript).
- **Batch ASR** — complete recording in, full transcript out; no partials needed.
- **Streaming ASR** — live audio in, text out while speech happens (e.g. live captions); must show text before hearing everything.
- **Partial transcript (interim)** — current best guess so far; can change.
- **Final transcript (final result)** — settled answer for a segment; does not change.
- **Chunk** — small audio piece, about every 100 ms.
- **Features** — numbers describing the sound (energy per pitch over time).
- **Encoder / decoder** — encoder works out which speech sounds are present and keeps memory of heard audio; decoder produces the text.
- **CTC, RNN-T** — methods supporting step-by-step streaming output.
- **Lookahead** — short wait (a few hundred ms) to hear what comes next; better guesses, later text.
- **Beam search / beam** — decoder keeps several top candidate sentences.
- **Endpointing** — detecting where a piece of speech ends.
- **VAD** — Voice Activity Detection: small model answering "is someone speaking now?".
- **Rescoring** — rescoring beam candidates in a second pass.
- **Inverse text normalization** — spoken to written forms ("twenty five dollars" to "USD 25").
- **Stability score** — how likely a partial is to stay the same.

## How It Works
### Example output
For "I want to book a flight to Boston.":
partial "I", "I want", "I want to boot", "I want to book a", "I want to book a fight", "... fight to", "I want to book a flight to Boston", then final "I want to book a flight to Boston." Text grows word by word, some words change ("boot" to "book", "fight" to "flight"), and the final line has punctuation.

### Producing a partial transcript
Pipeline: speaker, microphone, chunks every 100 ms, streaming model, many partials then one final. Per chunk:
1. Convert raw sound to features.
2. Encoder processes features, keeping memory of audio already heard.
3. Decoder uses encoder output so far and picks most likely words.
4. Send the current best text as a partial.

Repeat for the next chunk; the model never waits for the speaker to finish.

### Why partials change
1. **Future not heard yet**: "boo..." could be boot, book, boom; the model guesses "boot" and fixes it as more audio arrives. Streaming systems keep recent words open for correction. Lookahead trades accuracy for delay.
2. **Later words give meaning**: "fight" vs "flight" sound close; "Boston" makes "book a flight to Boston" far more likely, learned from lots of text and speech. (Keyword boosting helps with domain words.)
3. **Beam search keeps several guesses**: e.g. "...book a fight" 0.48, "...book a flight" 0.45, "...boot a flight" 0.07; partial is the top one. After "Boston": "flight to Boston" 0.90, "fight to Boston" 0.08, "boot a flight to Boston" 0.02, so the partial changes.

### Deciding a transcript is final (endpointing)
- **Silence**: e.g. half a second, configurable.
- **VAD**: no speech for long enough closes the segment.
- **Maximum length**: close after a fixed duration so text is not partial forever.
- **Model-based end detection**: predicts the speaker is done from sound and words ("I want to book a flight to..." is unfinished even with a pause).

After finalizing, a new segment starts and partials begin again. Some services finalize pieces before speech ends and send a separate end-of-speech flag; one long sentence may arrive as 2 or 3 finals, which the app joins. A conversation is a series of segments, each: partials then one final.

### The final step
1. Optional second pass over the full segment with whole-sentence context: rescoring beam candidates or re-decoding the segment.
2. Pick the best candidate and lock it; drop others.
3. Clean and format: punctuation, capitals, inverse text normalization (e.g. "twenty five dollars" to "USD 25").
4. Send with an is_final flag; no more changes.

Final is more accurate because it had more time and context.

### How applications use them
Results carry a flag, e.g. `{ "transcript": "...", "is_final": false }` (names vary by service).
- **Live captions**: show partials immediately; final replaces partial for that segment.
- **Voice assistants and agents**: use partials to prepare early (understand request, draft reply), act (e.g. book flight) only on finals.
- **Meeting notes and records**: store only finals.
- **Stability score**: caption apps show stable words normally, unstable words lighter.

### Speed vs accuracy
| Property | Partial | Final |
|---|---|---|
| When sent | Many times while talking | Once per segment |
| Can change? | Yes | No |
| Speed | Very fast | Slower |
| Accuracy | Lower, incomplete audio | Higher, full segment |
| Formatting | Often plain words | Punctuation, capitals, numbers |
| Best for | Live display, early reaction | Actions, saved records |

Settings: shorter silence wait gives faster finals but may cut off someone pausing to think; longer wait avoids cutoffs but is later; more lookahead gives more accurate partials but appears later. Live captions need speed; a ticket-booking agent needs correct finals. See the real-time voice AI agent design for the full pipeline.

## Diagram(s)
### Streaming flow
```mermaid
flowchart TD
    S["Person speaking"] --> M["Microphone"]
    M --> C["Audio chunks (every 100 ms)"]
    C --> F["Features"]
    F --> E["Encoder (keeps memory)"]
    E --> D["Decoder + beam search"]
    D --> P["Partial transcript (may change)"]
    P -->|"next chunk"| C
    D --> EP{"Endpoint detected?"}
    EP -->|"yes"| FN["Second pass, lock best, format"]
    FN --> FT["Final transcript (is_final = true)"]
```

### Partial and final over time
```mermaid
sequenceDiagram
    participant U as Speaker
    participant A as ASR
    participant App as Application
    U->>A: audio chunk
    A->>App: partial "I want to book a fight"
    U->>A: audio chunk "to Boston"
    A->>App: partial "I want to book a flight to Boston"
    U->>A: silence
    A->>App: final "I want to book a flight to Boston."
```

## Trade-offs & Pitfalls
- Partials are fast but can change; never act on them for irreversible steps.
- Short silence timeout cuts people off; long timeout delays finals.
- Lookahead raises accuracy but delays text.
- Max-length limit forces splits during long uninterrupted speech.

## FAQ
- Partial = interim results? → Yes; finals are final results.
- Should a voice agent act on partials? → No; prepare early, act on finals.
- What is lookahead? → Small wait to hear what comes next; accuracy vs speed.
- What is stability score? → Likelihood a partial stays unchanged; used to style captions.

## Key Takeaways
- Streaming ASR must output text before hearing everything, so it emits partials then a final.
- Audio arrives in about 100 ms chunks; encoder keeps memory, decoder picks likely words.
- Partials change because of unheard future audio, later context, and competing beam candidates.
- Endpointing (silence, VAD, max length, model-based) decides when a segment is final.
- The final pass rescoring, locking, punctuation, and inverse text normalization make finals more accurate.
- Show partials, act on and store finals.
- Silence wait and lookahead are the speed vs accuracy knobs.
