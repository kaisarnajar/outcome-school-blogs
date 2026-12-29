# Why do speech LLMs lose reasoning ability compared to text LLMs?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/speech-llm-reasoning-gap)

## TL;DR
Speech LLMs reason worse than text LLMs on the same content because speech is a much longer and messier input, speech training pushes the model away from its text skills, there is little reasoning in speech data, and spoken replies leave no room for step-by-step thinking. This drop is called the modality gap. Modern fixes mostly let the model think in text, shorten the speech token list, protect the text LLM, or distill from the text model.

## Key Concepts
- **Speech LLM** — one model that takes speech in and often gives speech out, with no separate speech-to-text, LLM, and text-to-speech pipeline. It hears tone, pauses, emotion and can reply faster (no hand-off between three models).
- **Modality / modality gap** — a modality is a form of input (text, speech, images). The gap is the performance drop when the same content is given as speech instead of text. Measured on spoken versions of MMLU and BBH: accuracy drops across many speech LLMs.
- **Speech token** — a small time slice of audio taking one input position; roughly 12 to 50 per second, versus about 3 text tokens per second of speech (people speak 2 to 3 words per second).
- **Catastrophic forgetting** — losing old skills while learning new ones because the same parameters are updated.
- **Hidden representation / representational drift** — a layer's numeric meaning of the input; speech and text versions of the same sentence land in different places and drift further apart in deeper layers.
- **Chain of thought** — writing reasoning steps before the answer.
- **Adapter** — small connector that turns speech into something a frozen LLM understands.
- **Distillation** — a student model learns from a teacher model's answers (and optionally hidden representations).

## How It Works

### The modality gap example
Question: pens at 3 rupees each, Riya buys 4, pays with a 20 rupee note, change? As text the model answers 8 (correct). As speech it answers 12 (wrong; it found the pens' cost but missed subtracting from 20). Same words, only the form differs.

### Five reasons
1. **Speech is a very long token list.**
   - "Riya buys four pens" is 4 text tokens but about 50 speech tokens (2 s at 25 tokens per second).
   - Meaning is spread thin: no single speech token holds the whole word "pens"; the model must gather meaning from many tokens before thinking.
   - Related parts are far apart: "3 rupees", "4 pens", "20 rupee note" are about 15 text tokens apart but over a hundred speech tokens apart, so attention has a harder job.
   - Effort goes to building the sentence, leaving less for the math.
2. **Speech carries more than words.**
   - Speaker identity, accent, emotion and tone, speed and pauses, background noise, room echo, all mixed with the words.
   - Mostly irrelevant for reasoning but still processed; the model must separate "what was said" from "how it was said", using capacity.
   - Listening is imperfect: hearing "fourteen" for "four" makes correct reasoning give a wrong answer. Text input has no such risk.
3. **Speech training makes the model forget.**
   - Most speech LLMs start from a strong text LLM (trained on trillions of text tokens), then train on speech, often updating the same parameters.
   - Speech training teaches sound-to-word mapping, not math or logic, so listening and speaking improve while reasoning slowly weakens (catastrophic forgetting).
   - Representational drift: reasoning skills learned on text representations work less well on speech representations.
4. **Much less speech data.**
   - Text has books, articles, code, math solutions, step-by-step explanations; speech is mostly audiobooks, podcasts, calls, interviews, read-aloud sentences. Step-by-step spoken reasoning in recordings is very rare, so the model links speech with casual talk.
5. **Speaking aloud leaves no room to think.**
   - Text LLMs use chain of thought (4 pens x 3 = 12, 20 - 12 = 8). Each written step feeds the next.
   - Speech LLMs: speaking every step is annoying (users want short, natural replies), so they are trained for short answers. Also generating speech is expensive (many tokens per second), slow, and the long list again hurts tracking.
   - The model jumps straight to the answer, causing more mistakes.

| Property | Text data | Speech data |
|---|---|---|
| Amount | Trillions of tokens | Much smaller |
| Tokens per second of speech | About 3 | About 12 to 50 |
| Extra details | Almost none | Voice, tone, noise, echo |
| Step-by-step reasoning | Very common | Very rare |
| Mistakes in input | None (exact text) | Possible (mishearing) |

### Fixes
1. **Think in text, speak in audio (text-first generation).** Understand speech, reason and answer in text, then convert to audio.
   - Moshi generates text tokens alongside audio tokens, the "inner monologue", as a guide for speech.
   - Qwen2.5-Omni: Thinker-Talker; the Thinker (LLM) understands input and writes the text answer, the Talker turns it into speech.
   - Helps reason 5: fewer text tokens, reasoning kept in the LLM's strongest form.
2. **Think silently while speaking.** Hidden text reasoning the user never hears while audio plays. STITCH alternates chunks of silent thinking and spoken answer; making a chunk of audio takes less time than playing it, so spare time is used to write the next thinking chunk. Chain-of-thought benefit with very little waiting.
3. **Fewer speech tokens per second.** Targets reason 1. GLM-4-Voice tokenizer: 12.5 tokens per second (the low end of 12 to 50); each token holds more meaning and key parts stay closer.
4. **Protect text skills.** Targets reason 3.
   - Freeze the LLM and train only an adapter; reasoning is not overwritten, but the adapter must still convert long, noisy speech well.
   - Or keep text data in the training mix; interleave text and speech in the same examples (as GLM-4-Voice) so spoken and typed sentences are learned as equivalent.
5. **Distillation.** Text LLM as teacher (gets text question), speech LLM as student (gets the same question as speech) trained to give the same answer, sometimes with similar hidden representations. Pulls speech representations toward text and recovers much of the lost reasoning.

## Diagram(s)

### Why reasoning drops
```mermaid
flowchart TD
    A["Strong text LLM<br/>reasoning and knowledge"] --> B["Speech training"]
    B --> C["Speech LLM<br/>listens and speaks"]
    C --> D["Weaker reasoning<br/>modality gap"]
    E["Long token list<br/>12 to 50 per second"] --> D
    F["Extra info and mishearing"] --> D
    G["Forgetting and drift"] --> D
    H["Little spoken reasoning data"] --> D
    I["No spoken chain of thought"] --> D
```

### Text-first generation
```mermaid
flowchart TD
    A["User speech"] --> B["Understand the speech"]
    B --> C["Think and answer in text"]
    C --> D["Turn the text into audio"]
    D --> E["Spoken reply"]
```

## Trade-offs & Pitfalls
- A frozen LLM with an adapter does not fully close the gap; the adapter must still handle long, noisy speech.
- Pipelines (speech-to-text, LLM, text-to-speech) keep text reasoning but give up the single-model benefits (tone awareness, lower hand-off delay).
- Spoken chain of thought makes replies long and slow; hence silent thinking or text-first approaches.
- Small listening errors at the start propagate to wrong final answers.

## FAQ
- **Representational drift?** Spoken and typed versions of a sentence get different hidden representations that diverge in deeper layers, so text-learned reasoning transfers worse.
- **Does freezing the text LLM fully solve it?** No; it prevents overwriting but the adapter quality still limits reasoning.
- **Why not speak the reasoning steps?** Users want short replies and speech generation is expensive, so models skip steps.
- **Tokens per second of audio?** About 12 to 50 speech tokens versus about 3 text tokens; GLM-4-Voice uses 12.5.

## Key Takeaways
- The modality gap is the accuracy drop when the same question is spoken instead of typed.
- Speech is about 12 to 50 tokens per second versus about 3 for text, spreading meaning thin and stretching distances.
- Speech carries speaker, emotion, noise and echo, and listening errors compound into wrong answers.
- Speech training on an LLM causes catastrophic forgetting and representational drift away from text.
- Speech data is smaller and has very little step-by-step reasoning.
- Short spoken replies remove chain of thought, so the model answers directly and errs more.
- Fixes: think in text (Moshi, Qwen2.5-Omni), think silently (STITCH), fewer tokens per second (GLM-4-Voice), frozen LLM or mixed text training, and distillation from the text model.
