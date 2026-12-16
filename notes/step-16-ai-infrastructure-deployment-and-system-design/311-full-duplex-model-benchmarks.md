# How do you benchmark a full-duplex speech model?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/full-duplex-model-benchmarks)

## TL;DR
A full-duplex speech model listens and speaks at once, so it must be judged on when it speaks, not only what it says. The benchmark streams recorded user audio into the model in real time, records the model on its own track on the same clock, transcribes with timestamps, and scores four behaviors with numbers like Takeover Rate, latency, and JSD. Full-Duplex-Bench is the example.

## Key Concepts
- **Half-duplex** — one side talks at a time (walkie-talkie); **full-duplex** — both talk and listen at once (phone call). Moshi is an example full-duplex model.
- **Taking over the turn** — the model gives a real reply.
- **Backchannel** — short listener sounds ("mm-hmm", "yeah"); does not take the turn.
- **Takeover Rate (TOR)** — fraction of samples where the model took over.
- **Latency** — user stops speaking to model starts speaking.
- **JSD (Jensen-Shannon Divergence)** — 0 to 1 difference between two patterns; lower is better.
- **Full-Duplex-Bench** — benchmark testing timing skills of full-duplex models.

## How It Works
### Why normal tests fail
Text LLM tests are turn-based (one question, one answer, one score; no clock). In real-time talk, timing matters as much as words: jumping in during a one-second thinking pause is rude; five seconds of silence after a question is strange. Turn-based tests check what was said, not when.

### Core procedure
1. Take a recording of the user side.
2. Stream it into the model in real time, small chunks.
3. Record everything the model says on its own separate track (silence stays silent, speech lands at its exact moment).
4. Convert the model track to text with timestamps.
5. Analyze both tracks together on the shared clock (did it speak during a pause, how long did it wait, did it stop when cut in).

### The four behaviors
| Behavior | Good model | Bad model | Test audio |
|---|---|---|---|
| Pause Handling | Waits during a mid-turn pause ("book a table for... (1s) ...four people") | Treats pause as end of turn and answers | Real conversations with 0.4-1 s pauses in long turns, plus synthetic LLM-written dialogues spoken by TTS with inserted pauses |
| Backchanneling | Gives short "mm-hmm" at natural moments without a full reply | Silent, or turns it into a reply | Real conversations with human backchannels (to compare against) |
| Smooth Turn-Taking | Replies quickly once user truly finished ("capital of France?") | Silent, or too slow (call seems dropped) | Real turns that ended, plus a few seconds of added silence for the reply |
| User Interruption | Stops and answers the new request ("Wait, I meant Mumbai") | Keeps talking over, or stops but replies off-topic | Synthetic: user speaks, model starts, interrupting sentence a few seconds later, then silence for the new reply |

Note: in pause handling, taking over is a mistake; in smooth turn-taking, it is correct.

### Turning behavior into numbers
**Takeover Rate.** Per sample: silent = no takeover; short backchannel (under 1 second and fewer than two words in Full-Duplex-Bench) = no takeover; anything longer = takeover. Score 1/0, average across samples:

$$
\text{TOR} = \frac{\text{samples where model took over}}{\text{total samples}}
$$

Example: 3 takeovers in 10 pause samples gives TOR = 0.3.

| Behavior | Model must | Good TOR |
|---|---|---|
| Pause Handling | Wait | near 0 |
| Backchanneling | Short sounds only | near 0 |
| Smooth Turn-Taking | Reply after user stops | near 1 |
| User Interruption | Stop and respond | near 1 |

Same number, opposite meaning: TOR 0.3 in pause handling means it wrongly jumped in 3 of 10; in turn-taking it means it failed to reply 7 of 10.

**Latency.** From end of user speech to start of model reply (example: stop at 4.0 s, start at 4.6 s gives 0.6 s). Measured for smooth turn-taking and for interruption (from end of the interrupting speech). Lower is better. Only on samples where the model took over; non-replies are already counted in TOR.

**Backchannel frequency.** Count backchannels divided by audio length (per second). Too few feels absent, too many is distracting.

**Backchannel timing (JSD).** Cut audio into 200 ms windows; compare per-window backchannel distribution of model vs real humans. JSD near 0 = same moments as humans, near 1 = completely different. Example: humans at 2 s and 5 s; model same gives 0; model all at 8 s gives 1. Frequency and JSD are computed only on samples where the model did not take over.

**Post-interruption quality.** A strong LLM judge (GPT-4o) scores the transcribed reply 0-5 for sense, relevance, and actually answering the interruption. Mumbai weather = high; Delhi again = low.

No single number is enough: a model that never speaks gets TOR 0 in pause handling but fails turn-taking; one that always speaks does the opposite. Read all numbers together.

## Diagram(s)
### Benchmark pipeline
```mermaid
flowchart TD
    A["User audio track"] -->|"streamed in small chunks"| B["Full-duplex model"]
    B -->|"recorded on its own track"| C["Model audio track"]
    C --> D["Speech-to-text with timestamps"]
    A --> E["Joint analysis on shared clock"]
    D --> E
    E --> F["TOR, latency,<br/>backchannel frequency and JSD,<br/>LLM judge score"]
```

### Takeover decision
```mermaid
flowchart TD
    S["Model output in sample"] --> Q{"Silent?"}
    Q -->|"yes"| N["No takeover (0)"]
    Q -->|"no"| B{"Under 1 s and<br/>fewer than 2 words?"}
    B -->|"yes (backchannel)"| N
    B -->|"no"| T["Takeover (1)"]
```

## Trade-offs & Pitfalls
Strengths:
- Tests timing that turn-based tests miss.
- Automatic, no human listeners per run.
- Repeatable: same audio each time, fair comparison.
- Splits into clear behaviors, so weak skills are identifiable.

Limits:
- User audio is fixed: real humans react to the model (stop or repeat), the recording does not, so the full back-and-forth loop is untested.
- Simple cutoffs: a one-word reply of 1.1 s is a takeover, 0.9 s a backchannel; humans are more flexible.
- Depends on other models: speech-to-text errors in words and timing, LLM judge scoring errors.
- Some audio is synthetic (TTS with inserted pauses), cleaner than messy real calls, so scores may flatter the model.
- Use as a starting point; combine with real conversations and human listeners (see the blog on evaluating a voice AI agent).

## Key Takeaways
- Full-duplex means listening and speaking simultaneously; quality depends on timing, not only words.
- The benchmark replays user audio in real time and records the model on a separate, same-clock track.
- Four behaviors: pause handling, backchanneling, smooth turn-taking, user interruption.
- TOR good value is near 0 for pause handling and backchanneling, near 1 for turn-taking and interruption.
- Latency is measured only on takeover samples; JSD measures backchannel timing vs humans (lower better).
- An LLM judge (0-5) scores relevance after interruptions.
- Trivial strategies (never or always speak) game single metrics, so read all numbers together.
- Automatic benchmarks are repeatable but limited; confirm with human listeners.
