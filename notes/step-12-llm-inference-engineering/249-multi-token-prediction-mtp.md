# Multi-Token Prediction (MTP)

> **Step 12: LLM Inference Engineering** · ⏱️ 15 min read · [Read original](https://outcomeschool.com/blog/multi-token-prediction-mtp)

## TL;DR
Multi-Token Prediction (MTP) trains an LLM to predict several upcoming tokens at each position instead of only the next one, using extra heads or modules on top of a shared trunk. This gives a denser training signal and pushes the model to plan ahead. After training, the extra guesses can drive self-speculative decoding for faster generation without changing the output.

## Key Concepts
- **Token** — word or part of a word (the blog treats one word as one token).
- **Next-Token Prediction** — standard training: guess the next token; almost every popular LLM is trained this way. Generation is also one token at a time.
- **Loss** — how wrong a guess is; lower is better.
- **Trunk** — the big main body (stacked Transformer layers) producing a hidden state (numbers per position).
- **Output head** — small final layer turning the hidden state into a token guess.
- **Denser training signal** — more learning from every sentence (several targets per position).
- **Speculative decoding** — quickly guess several tokens, then verify all together with the main model in one step.
- **Self-speculative decoding** — the model drafts for itself using its own extra heads (no separate small draft model).
- **Embedding** — list of numbers representing a token.

## How It Works

### Normal learning and its problems
- Text "The cat sat on the mat": see "The", guess "cat"; see "The cat", guess "sat"; and so on. Wrong guesses update parameters.
- **Problem 1: short-term thinking.** Many next tokens are easy ("the" after "on"), giving less pressure to plan ahead. Analogy: a chess student who also asks what happens two or three moves later learns deeper. In code or math, knowing where the whole function is going helps write the next line.
- **Problem 2: slow generation.** One token per step means a 1,000-token answer needs 1,000 full-model steps.

### What MTP is
- At every position predict the next several tokens (example n = 3): "The" gives cat, sat, on; "The cat" gives sat, on, the; "The cat sat" gives on, the, mat.
- First target is the normal next token; the others force looking further ahead.

### MTP during training
- Keep the same trunk, add extra heads: Head 1 = normal next-token (+1), Head 2 = +2, Head 3 = +3, Head 4 = +4.
- Each head has its own loss; total loss is the sum. All heads share the trunk, so the hidden state must serve all of them, which forces it to understand where the text is going.

### Design 1: Parallel heads (Meta)
- From the 2024 paper "Better & Faster Large Language Models via Multi-token Prediction" (Gloeckle et al., Meta).
- Heads sit side by side, each using the same trunk hidden state, independent of other heads' guesses. Each head is one extra Transformer layer; all share the final layer that maps numbers to tokens.
- Pro: simple, all work at once. Con: Head 2 does not know Head 1's guess, so guesses may not fit together.
- Results: 4-token prediction worked well, gains grew with model size. 13B model solved 12% more on HumanEval and 17% more on MBPP (coding tests) than a similar next-token model; up to 3x faster generation.
- Each head outputs over the full (large) vocabulary, so holding all in memory is costly; the paper processes heads one after another in training.

### Design 2: Sequential modules (DeepSeek-V3, December 2024)
- Extra predictions chained as MTP modules. At "The", main model predicts "cat"; the module predicts "sat".
- Module input: main model hidden state at "The" plus the embedding of the actual next token "cat"; joined, passed through one Transformer block, then the shared output head predicts "sat". So it knows the previous token, keeping cause and effect.
- Details: depth 1 (one extra token beyond next); embedding layer and output head shared with the main model (few new parts); MTP loss weighted by lambda = 0.3 for the first 10 trillion tokens and 0.1 for the remaining 4.8 trillion, keeping the main goal dominant; after training the module can be discarded or kept for faster generation.
- Pro: guesses fit together better. Con: steps run sequentially, a bit more work.

### Faster generation (self-speculative decoding)
- Analogy: a student writes the whole answer, the teacher checks it in one go, keeps correct parts, fixes the first mistake.
- Normally needs a second smaller draft model; with MTP the heads are already inside the model.
1. Reading "The cat": Head 1 guesses "sat", Head 2 "on", Head 3 "the".
2. Main model checks all together in one step (about the same time as generating one token, because positions run in parallel).
3. Example: check agrees with "sat" and "on" but says "a" instead of "the": keep sat, on, and use "a".
4. Repeat from the new position. 3 tokens in one round instead of 1; output is exactly what the main model would write since every token is checked.
- DeepSeek-V3: the second token was accepted 85% to 90% of the time, about 1.8x more tokens per second.

### Code idea (building targets)
```python
tokens = ["The", "cat", "sat", "on", "the", "mat"]
n = 3
for i in range(len(tokens) - 1):
    seen = tokens[: i + 1]
    targets = tokens[i + 1 : i + 1 + n]
```
- Prints e.g. `The -> ['cat','sat','on']` ... `The cat sat on the -> ['mat']`. Head k learns from the k-th target; near the end fewer heads get targets.

### Next-Token vs Multi-Token Prediction
| Point | Next-Token | Multi-Token |
|---|---|---|
| Targets per position | 1 | Several, 2 to 4 |
| Output heads | 1 | 1 main + extra heads or modules |
| Learning signal | One guess | Denser |
| Planning ahead | Weak pressure | Stronger |
| Training cost | Lower | A little higher |
| Generation speed | 1 token per step | Faster with self-speculative decoding |
| After training | Used as is | Extra heads kept or discarded |

## Diagram(s)

### Parallel heads vs sequential module
```mermaid
flowchart TD
    T["Text"] --> K["Trunk (Transformer layers)"]
    K --> H["Hidden state"]
    H --> H1["Head 1: token at +1"]
    H --> H2["Head 2: token at +2"]
    H --> H3["Head 3: token at +3"]
    H --> M["MTP module (DeepSeek-V3)<br/>hidden state + embedding of next token"]
    M --> B["One Transformer block"]
    B --> SH["Shared output head: token at +2"]
```

### Self-speculative decoding round
```mermaid
sequenceDiagram
    participant M as Model heads
    participant V as Main model check
    M->>V: Draft sat, on, the (heads 1 to 3)
    V->>V: Verify all drafts in one parallel step
    V-->>M: Accept sat and on, replace the with a
    M->>M: Continue from new position
```

## Trade-offs & Pitfalls
- Works well: large models (gains grow with size); code and structured tasks where planning matters; fast generation via cheap drafts.
- Fails or costs: small models can get slightly worse (guessing far ahead is too hard); far guesses (+3, +4) are wrong more often so accepted less in speculative decoding; extra heads need extra training memory; the number of future tokens must be tuned per use case (Meta found 4 good, DeepSeek-V3 used depth 1).

## Key Takeaways
- MTP predicts several future tokens per position using a shared trunk plus extra heads or modules; total loss is the sum of the heads' losses.
- It gives a denser training signal and pressure to plan ahead.
- Meta: parallel independent heads, simple but guesses may not fit together; 4 tokens, +12% HumanEval, +17% MBPP at 13B, up to 3x faster.
- DeepSeek-V3: sequential module using previous token's embedding, depth 1, shared embedding and head, lambda 0.3 then 0.1.
- Self-speculative decoding uses MTP heads as the draft; every token is verified, so output is unchanged (85-90% acceptance, about 1.8x tokens per second).
- No separate draft model needed; MTP heads can be discarded after training or kept for speed.
- Best for large models and code; small models may suffer, and far-ahead guesses are accepted less often.
