# How do speech models predict backchannels like "mm-hmm"?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 17 min read · [Read original](https://outcomeschool.com/blog/backchannel-prediction)

## TL;DR
Speech models listen to the speaker continuously and predict, moment by moment, whether the speaker is giving a short opening for a listener "mm-hmm" while keeping the turn. They learn the cues (pitch drop, short pause, phrase completion, words) from recorded two-person conversations, either via a dedicated predictor, Voice Activity Projection (VAP), or a full-duplex model.

## Key Concepts
- **Backchannel** — short listener sound ("mm-hmm", "uh-huh", "yeah", "right", "okay", "wow") showing attention without taking the turn. Speaker uses the main channel; listener signals on the back channel.
- **Turn detection** — "Has the person finished?" Backchannel prediction asks "Is the person giving a small opening and will they continue?"
- **Voice Activity Projection (VAP)** — model listening to both speakers that predicts who speaks in roughly the next 2 seconds.
- **Full-duplex model** — listens and speaks simultaneously (e.g. Moshi), two audio streams.

## How It Works
### Why assistants need it
- Humans expect "mm-hmm"; 30 s of silence makes the user ask "Hello?". Backchannels make the assistant feel attentive and encourage talking (support calls, interviews, language practice).
- Timing is hard: mid-word is rude, too often is fake, after the speaker finished sounds like not listening. So it is a prediction problem: is now a good time for a short "mm-hmm"?

### Backchannel vs taking the turn
| Situation | Speaker | Listener | Next speaker |
|---|---|---|---|
| Stay silent | Mid-thought | Nothing | Speaker |
| Backchannel | Brief pause, will continue | "mm-hmm" | Speaker |
| Take turn | Finished | Full reply | Listener |

A backchannel does not change who holds the turn.

### Clues in the voice
1. **Pitch drop** — short low-pitch stretch near the phrase end (English, Japanese), e.g. on "market".
2. **Short pause** — a fraction of a second after a complete phrase invites a backchannel; a very long pause usually means finished.
3. **End of a meaningful chunk** — "yesterday I went to the market" yes, "...went to the" no.
4. **Loudness and speed** — slightly softer or slower at phrase end.
- Early systems used hand-written rules on these; they miss good moments and pick wrong ones. No single clue is enough (pitch drop alone is not "say mm-hmm"); the combination is. Hence learned models.

### Learning from conversations
1. Collect two-channel recordings (telephone calls are common).
2. Mark every listener backchannel while the other holds the turn as "good moment"; all else is "not".
3. Slice speaker audio into small steps (~20 ms); model gets sound so far, sometimes words.
4. Train to answer "Will the listener backchannel in the next short moment?"
- Over thousands of hours it learns which combinations of pitch, pause, loudness, words precede a backchannel, with no hand rules. (Same training style as a turn detection model.)

### Predicting the future (VAP)
- Predicts, for each of two people, speaking vs silent over the next ~2 s, split into four parts (short near the present, longer further out), giving a probability per pattern.
- Backchannel shape: listener speaks briefly in the first part, speaker silent only then, speaker speaking again afterwards. Turn-take shape: speaker silent throughout, listener speaking throughout.
- Reading the predicted future: speaker continues and listener silent means stay silent; brief listener sound then speaker continues means backchannel; speaker stops and listener speaks long means take the turn.
- Needs no backchannel labels, only who-spoke-when from two-channel audio. Researchers also fine-tuned a trained VAP model on marked backchannels so it predicts timing and type for every slice in real time.

### Deciding when and what to say
1. Model gives a score 0-1 (with VAP, total probability of backchannel-shaped patterns).
2. Compare to a threshold (e.g. 0.7).
3. Rate-limit: wait a few seconds between backchannels.
4. Pick the sound: neutral "mm-hmm" vs emotional "wow"/"oh no" (e.g. after "my car broke down on the highway"), using words and emotion in voice.
5. Play quickly and softly; a late (1 s) backchannel sounds odd, so keep a few short sounds pre-ready.

Walkthrough at threshold 0.7:
| User says | Score | Decision |
|---|---|---|
| "I called the bank" (short pause) | 0.82 | Say "mm-hmm" |
| "and they told me" (short pause) | 0.35 | Stay silent (phrase incomplete) |
| "to wait for a week." (long pause) | 0.20 | Take the turn (turn detection says finished) |

### Full-duplex approach
- No separate backchannel model: the main model always produces its own stream (mostly silence) and, trained on real conversations, emits a short "mm-hmm" where humans did.
- Pro: timing and sound come from the model that understands the whole conversation, so natural. Con: harder to control; no single threshold, must change data or training.

## Diagram(s)
### Decision flow at a pause
```mermaid
flowchart TD
A["Speaker pauses"] --> B["Model scores cues:<br/>pitch, pause, words, loudness"]
B --> C{"Backchannel score<br/>above threshold?"}
C -->|"yes"| D{"Said one recently?"}
D -->|"no"| E["Play soft short sound<br/>speaker keeps turn"]
D -->|"yes"| F["Stay silent"]
C -->|"no"| G{"Turn finished?"}
G -->|"yes"| H["Take the turn<br/>full reply"]
G -->|"no"| F
```

## Trade-offs & Pitfalls
- **Works well:** long stories with clear phrases and short pauses; clean audio; language and style similar to training data.
- **Fails:** noise hides pitch and pauses; flat voices or many mid-phrase pauses; different language or culture (Japanese speakers backchannel more than English; English-only model misbehaves); backchannel mistaken for turn end (assistant interrupts); user's "mm-hmm" mistaken for an interruption (assistant should keep talking); slow processing makes the sound late.

## Key Takeaways
- A backchannel keeps the speaker's turn; it is "I'm listening", not a reply.
- Cues: pitch drop, short pause, completed phrase, softer/slower speech, and words; no single cue suffices.
- VAP predicts who speaks in the next ~2 s and yields backchannel prediction without special labels.
- Score vs threshold, rate limit, choose sound type, play fast and soft.
- Full-duplex models learn backchannels implicitly but are harder to tune.
- Cultural and language differences affect backchannel behaviour.
