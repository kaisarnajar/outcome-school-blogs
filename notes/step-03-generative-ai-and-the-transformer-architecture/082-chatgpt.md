# How does ChatGPT work in Simple Terms?

> **Step 3: Generative AI and the Transformer Architecture** · ⏱️ 10 min read · [Read original](https://outcomeschool.com/blog/chatgpt)

## TL;DR
ChatGPT predicts the next token, a small piece of a word, again and again until the answer is complete. It is an LLM that learned this by reading huge amounts of text, then was trained further to follow instructions and give helpful answers. It has no memory of its own; the app resends the whole conversation each time.

## Key Concepts
- **Next-token prediction** — the model's one job: given text, predict what comes next, append it, repeat (like phone autocomplete, but far more capable). This is why answers appear piece by piece.
- **Token** — a small piece of text: a full word ("cat"), part of a word ("unbelievable" = "un" + "believ" + "able"), or punctuation ("."). About 0.75 English word per token, so 100 tokens is about 75 words.
- **Embedding numbers** — each token becomes a list of numbers; similar meanings ("happy", "glad") get similar numbers.
- **Attention** — the ability to look at all earlier tokens and decide which matter; main idea of the Transformer. GPT = Generative Pre-trained Transformer.
- **Parameters** — billions of numbers inside the model that store what it learned.
- **System prompt** — hidden app instruction such as "You are a helpful assistant".
- **Context window** — the limit, in tokens, on how much text the model can see at once.
- **Hallucination** — a confident-sounding but wrong answer.

## How It Works
### The one job: predict the next token
"The capital of France is" -> "Paris" -> "." -> end. A 300-word answer is built one small piece at a time.

### Picking the next token
- The model scores every token it knows (about 100,000 or more) as a probability.
- Example, "I drank a cup of": tea 45%, coffee 40%, water 10%, milk 5%.
- It picks one, usually a high-probability one but not always the top. This randomness makes answers natural and explains why the same question can give slightly different answers.
- It knows "tea" is likely and "car" is not because attention picks up "drank" and "cup".

### Training in three stages
1. **Pre-training** — read trillions of tokens (books, websites, code); hide the next token, predict it, check, adjust parameters slightly. Learns grammar, facts, reasoning patterns, but only continues text. After this stage, "What is the capital of France?" may be continued with "What is the capital of Germany?" because question lists are common online.
2. **Instruction tuning** — train on human-written question and good-answer examples, so it behaves as an assistant instead of continuing text.
3. **Human feedback (RLHF)** — model writes several answers; people rank them; model learns to give preferred answers: helpful, clear, safe.

### What happens when we send a message
Example: "Give me a name for a pet cat."
1. Our message is combined with the system prompt and earlier messages.
2. All text is split into tokens, then turned into numbers.
3. The model uses attention and gives a probability to every possible next token.
4. One token is picked, e.g. "How".
5. It is appended and the model predicts again: "about", "Whiskers", "?".
6. A special end token predicted means the answer is complete; each token is shown as soon as it is ready.

Result: "How about Whiskers?"

### Memory of the conversation
- The model remembers nothing between messages; the app resends the whole conversation plus the new message. So "Make it shorter" works because the earlier answer is in the text.
- If the conversation exceeds the context window, the oldest parts are dropped or shortened and become invisible.
- The separate **memory feature** saves a few facts (name, preferences) and adds them to the text of new conversations. The model is unchanged; the app just gives it more text.

### Why wrong answers happen
- It predicts likely tokens; it does not look up facts in a database (unless given a tool such as web search).
- When it does not know, it does not stop; it writes plausible text. Example: a made-up founding year for a tiny, rarely mentioned company.
- Web search: app searches, adds results to the text, model answers from them. Still verify important facts (medical, legal).

## Diagram(s)
### Generation loop
```mermaid
flowchart TD
    A["User message + system prompt + history"] --> B["Split into tokens"]
    B --> C["Tokens to numbers"]
    C --> D["Attention: probability for every next token"]
    D --> E["Pick one token"]
    E --> F{"End token?"}
    F -->|"no"| G["Append token to text"]
    G --> D
    F -->|"yes"| H["Answer complete"]
```

### Three training stages
```mermaid
flowchart LR
    A["Pre-training<br/>knows language and facts"] --> B["Instruction tuning<br/>answers like an assistant"] --> C["RLHF<br/>helpful, clear, safe"]
```

## Trade-offs & Pitfalls
- Hallucination: confident but wrong; verify important facts.
- Randomness in picking tokens means answers differ between runs.
- Context window limit: long conversations lose their oldest parts.
- By default it does not browse the internet; only with a tool like web search.

## FAQ
- **Does ChatGPT look up answers online?** — Not by default; only with a tool like web search, whose results are added to the text.
- **Why different answers to the same question?** — Probabilities plus slightly random token choice.
- **What does GPT stand for?** — Generative Pre-trained Transformer; Transformer's core idea is attention.
- **Does memory change the model?** — No; the app only adds saved facts to the text.

## Key Takeaways
- ChatGPT repeatedly predicts the next token until an end token.
- Tokens are word pieces (about 0.75 word each) turned into numbers.
- Attention lets the model weigh which earlier tokens matter; it is the Transformer's core.
- Training: pre-training, instruction tuning, then RLHF.
- The model is stateless; the app resends the full conversation, limited by the context window.
- Hallucinations arise because it generates likely text rather than looking up facts; tools like web search help.
