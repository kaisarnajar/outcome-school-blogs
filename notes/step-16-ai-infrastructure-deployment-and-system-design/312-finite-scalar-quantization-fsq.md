# How does finite scalar quantization (FSQ) work for speech tokens?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/finite-scalar-quantization-fsq)

## TL;DR
FSQ turns each speech frame into a token by projecting the frame vector down to a few numbers, bounding each with tanh, rounding each to one of a few allowed values, and reading the combination as one token ID. There is no learned codebook, so almost every possible token gets used, unlike vector quantization (VQ), which suffers codebook collapse.

## Key Concepts
- **Token** — small input piece with an ID from a fixed list. LLMs read and predict token IDs, so speech needs tokens too.
- **Frame vector** — encoder output for a short audio slice (for example 25 frames per second), a list of numbers.
- **Quantization** — mapping any value to one value from a small fixed set (like 22.37 degrees rounded to 22).
- **VQ codebook** — learned table of code vectors, where the position is the token ID.
- **Codebook collapse** — only a small part of VQ codes ever get used.
- **Scalar / finite** — FSQ treats each number on its own (scalar) and allows only a limited set of values (finite), such as -1, 0, 1.
- **Levels** — number of allowed values per number.
- **Implicit codebook** — not stored anywhere, defined by the rule "every combination".
- **Straight-through estimator** — trick for learning through rounding.

## How It Works

### Vector Quantization and its problem
- VQ compares a frame vector with every code (for example 4,096) and picks the closest. The codebook is learned with the encoder.
- Collapse: codes that get picked get updated and move closer to the data, so they get picked again, while unpicked codes stay dead. In the CosyVoice 2 paper, a 4,096-code VQ used only 963 codes, about 23%.
- Fixes add complexity: extra loss terms, resetting dead codes, careful tuning, which make training fragile.
- Stacked codebooks per frame (RVQ) are covered in the low frame-rate codecs blog.

### FSQ step by step (one frame)
Analogy: 8 three-position switches give 3^8 = 6,561 settings. Each number is a switch, and the combination is the token.

1. **Project down** — a small learned layer reduces the long vector to a few numbers, for example 8. Example uses 3: `[2.31, 0.04, -0.87]`.
2. **Bound** — squash each number into a fixed range, commonly with tanh (range -1 to 1): `[0.98, 0.04, -0.70]`.
3. **Round** — to the nearest allowed value (here -1, 0, 1): `[1, 0, -1]`. With 3 numbers x 3 values there are 3 x 3 x 3 = 27 possible tokens.
4. **Project back up** — another learned layer restores the full-size vector for the rest of the model.

Levels can differ per number. The FSQ paper uses levels `[8, 5, 5, 5]`, giving 8 x 5 x 5 x 5 = 1,000 tokens. For more levels the bounded range is stretched before rounding: with 5 levels the range is -2 to 2 and the values are -2, -1, 0, 1, 2.

### Rounded numbers to a token ID
Read the rounded list as digits in a base-3 number, first position as the ones place (worth 1, then 3, then 9).
- Shift by +1 so digits start at 0: `[1, 0, -1]` becomes `[2, 1, 0]`.
- Token ID = 2 x 1 + 1 x 3 + 0 x 9 = 5.
- Every combination gives a unique ID from 0 to 26, and the ID can be reversed back to the numbers.

### Learning through rounding
Rounding blocks gradients: changing 0.04 to 0.05 still rounds to 0, so no learning signal. Fix is the straight-through estimator:
- Forward pass uses the real rounded value.
- Backward pass pretends rounding was absent and passes the signal straight through.

```
h_rounded = h + (h.round() - h).detach()
```
`detach()` hides the bracketed part from learning, so forward equals `h.round()` and backward sees only `h`. VQ also uses this trick but still needs extra loss terms; FSQ does not. With no learned codebook there are no dead codes, since any combination is reachable by nudging the numbers, which gives very high codebook usage.

### CosyVoice 2 (Alibaba TTS)
An LLM generates speech tokens from text, then they become audio. Its tokenizer inserts an FSQ module inside the encoder of the speech recognition model SenseVoice-Large:
- Audio goes through the first part of the encoder into vectors.
- Each vector is projected to 8 numbers, each bounded and rounded to -1, 0 or 1.
- The 8 values are read as base 3 into one token ID, giving 3^8 = 6,561 tokens at 25 tokens per second.
- The rounded values are projected back up and continue through the rest of the encoder.

Core code:
```
h = project_down(x)               # 8 numbers per frame
h = h.tanh()                      # bound between -1 and 1
h = h.round() + 1                 # round to -1, 0, 1 then shift to 0, 1, 2
powers = 3 ** torch.arange(8)     # 1, 3, 9, 27, ...
token_id = (h * powers).sum(-1)   # base-3 number
```
Because it is trained inside a speech recognition model, tokens carry what is said, so they are called semantic speech tokens. Usage: VQ used about 23% of 4,096 codes, FSQ used 100% of 6,561. X-codec2 (used by the Llasa TTS model) uses a single FSQ layer to get one token stream an LLM can model directly.

## Diagram(s)

### FSQ pipeline for one frame
```mermaid
flowchart TD
    A["Frame vector from encoder<br/>hundreds of numbers"] --> B["Project down<br/>8 numbers"]
    B --> C["Bound with tanh<br/>range -1 to 1"]
    C --> D["Round to allowed values<br/>-1, 0, 1"]
    D --> E["Read as base-3 number<br/>token ID"]
    D --> F["Project back up<br/>full-size vector"]
    F --> G["Rest of the model"]
```

### VQ vs FSQ
| Point | VQ | FSQ |
|---|---|---|
| Codebook | Learned table of code vectors | No table, every combination is a code |
| Token found by | Nearest code in the table | Bound and round each number |
| Codebook usage | Often low (collapse) | Close to 100% |
| Extra training loss | Needed | Not needed |
| Stability | Needs tricks like resetting codes | Simple and stable |
| Codebook size | Number of codes in table | Product of levels, like 3^8 = 6,561 |

## Trade-offs & Pitfalls
- VQ: codebook collapse, extra losses, dead-code resets, fragile tuning.
- Rounding has zero gradient, so FSQ depends on the straight-through estimator.
- Codebook size is fixed by the levels (product of levels), not a learned table size.

## FAQ
- **Implicit codebook?** Not stored, defined by the rule. 8 numbers with 3 values each give 3^8 = 6,561 tokens with no table to learn.
- **Straight-through estimator?** Use real rounding forward, ignore it backward: `h + (h.round() - h).detach()`.
- **Who introduced FSQ?** Google researchers, 2023 paper "Finite Scalar Quantization: VQ-VAE Made Simple" (levels `[8, 5, 5, 5]` = 1,000 tokens).
- **CosyVoice 2 usage?** FSQ used 100% of 6,561 codes vs VQ 963 of 4,096 (about 23%), since there are no dead codes.

## Key Takeaways
- Speech models need tokens because LLMs predict from a fixed list, not smooth audio values.
- FSQ = project down, bound (tanh), round, read as a base-n number, project back up.
- Codebook size is the product of levels: 3^8 = 6,561, or 8 x 5 x 5 x 5 = 1,000.
- The codebook is implicit, so there is no learned table and no dead codes.
- The straight-through estimator lets gradients pass through rounding, with no extra loss terms.
- VQ suffers codebook collapse (963 of 4,096 codes used, about 23%), while FSQ reaches about 100% usage.
- CosyVoice 2 puts FSQ inside SenseVoice-Large's encoder for 25 semantic tokens per second.
