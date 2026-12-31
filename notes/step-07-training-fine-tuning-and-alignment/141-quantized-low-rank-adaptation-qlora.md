# How does QLoRA fine-tune on one GPU?

> **Step 7: Training, Fine-Tuning, and Alignment** · ⏱️ 20 min read · [Read original](https://outcomeschool.com/blog/quantized-low-rank-adaptation-qlora)

## TL;DR
QLoRA fine-tunes a large LLM on one GPU by storing the frozen base model in 4-bit and training only small 16-bit LoRA adapters on top. Three tricks (NF4, Double Quantization, Paged Optimizers) make this work. It cut the memory for fine-tuning a 65B model from more than 780 GB to under 48 GB.

## Key Concepts
- **Weights / parameters** — the billions of numbers that decide model behavior; training updates them.
- **Fine-tuning** — training an already trained model a bit more on our own data for a specific task.
- **Full fine-tuning** — update every weight; very memory hungry.
- **LoRA (Low-Rank Adaptation)** — freeze all weights, train only two thin matrices per weight matrix.
- **Rank** — the small inner size (e.g. 16) of the adapter matrices.
- **Adapters** — the small trained matrices A and B.
- **Quantization** — storing each number with fewer bits (less memory, less precision). 4 bits = only 16 possible values.
- **QLoRA** — Quantized + LoRA: frozen base in 4-bit, adapters in 16-bit (BFloat16). Introduced 2023 by Tim Dettmers et al.
- **Quantization constant** — per-block scale number saved to dequantize later.
- **Dequantization** — turning 4-bit weights back to 16-bit temporarily for the math.
- **Paged optimizer** — moves optimizer states to CPU RAM when the GPU is about to run out.

## How It Works

### Why full fine-tuning needs so much memory
GPU must hold, per weight: the weight (16-bit = 2 bytes), the gradient (2 bytes), optimizer states (Adam keeps two extra 32-bit numbers = 8 bytes), plus activations (in-between results needed for gradients).
- 2 + 2 + 8 = 12 bytes per weight before activations; with a 32-bit master copy of weights, 16 bytes.
- 65B model: 65,000,000,000 x 12 bytes = about 780 GB (matches the paper: over 780 GB). One GPU has 48-80 GB, so many GPUs are needed.

### LoRA
Weight matrix W (4096 x 4096, about 16.7M numbers) stays frozen. The change is written as $\Delta W = B \times A$ with B: 4096 x 16 and A: 16 x 4096 (rank 16).
- Trainable: 65,536 + 65,536 = 131,072 numbers, under 1% of 16.7M.
- Layer output: $\text{output} = W x + B A x$.
- Gradients and optimizer states are needed only for the tiny adapters, saving a huge amount of memory.
- But the frozen 65B model in 16-bit still takes 65B x 2 bytes = 130 GB. LoRA alone is not enough.

### Quantization
- 16-bit: 130 GB; 8-bit: 65 GB; 4-bit: about 33 GB for 65B, which fits a 48 GB GPU with room for training.
- Concern: rounding to 16 values may hurt quality and training through it. QLoRA answers both.

### QLoRA idea
- Frozen base stored in 4-bit (never trained, only read).
- Adapters in BFloat16, trained normally.
- When a layer computes, its 4-bit weights are dequantized to 16-bit for that moment, then the copy is thrown away.
- Gradients flow through the frozen 4-bit model to the adapters; frozen weights never change.
- Result: 65B fine-tuned on a single 48 GB GPU with full 16-bit fine-tuning quality on their tests. Guanaco reached 99.3% of ChatGPT on the Vicuna benchmark after 24 hours on one GPU.

### Trick 1: 4-bit NormalFloat (NF4)
- Trained weights follow a bell curve (normal distribution): most near zero, few large. Evenly spaced 16 values would waste levels on rare large values.
- NF4 places the 16 values by the bell curve so each value covers roughly the same number of weights: dense near zero, sparse at the edges (like more shops in the city center).
- Block-wise: split weights into blocks of 64, divide each block by its largest absolute value (so weights fall in -1..1); that divisor is the quantization constant. Round to nearest of 16 NF4 values; store 4-bit codes plus 1 constant per block.
- Tiny example (5-value grid -1.0, -0.3, 0.0, 0.3, 1.0): block 0.02, -0.05, 0.08, -0.16; constant 0.16; divided 0.125, -0.3125, 0.5, -1.0; nearest grid 0.0, -0.3, 0.3, -1.0; restored (times 0.16) 0.0, -0.048, 0.048, -0.16. Close but not exact; that loss is the price of memory saving.

### Trick 2: Double Quantization
- One 32-bit constant per 64 weights = 32/64 = 0.5 extra bits per weight, about 4 GB for 65B weights.
- Quantize the constants too: group them in blocks of 256 and store in 8-bit. Cost drops from 0.5 to about 0.127 bits per weight, saving about 0.37 bits per weight, about 3 GB for 65B.

### Trick 3: Paged Optimizers
- Memory use is not constant; a long training example spikes activations and can cause an out-of-memory crash.
- Optimizer states move to CPU RAM when the GPU is about to run out and return when needed, using NVIDIA unified memory (page-by-page automatic movement). Training slows a bit during the spike but does not crash.

### One training step (per layer)
1. Read the 4-bit NF4 weights and their constants.
2. Dequantize to 16-bit BFloat16.
3. Compute layer output with 16-bit W and add the LoRA adapter output.
4. Throw away the temporary 16-bit W; only 4-bit stays.
5. After all layers, compute the loss.
6. Backward pass: gradients pass through frozen weights (dequantized again briefly) but are stored only for A and B.
7. Optimizer updates only A and B (paged optimizer spills to CPU if tight). Repeat for the next batch.

### Memory math (65B)
- Full 16-bit: weights + gradients + Adam states, more than 780 GB.
- LoRA with 16-bit base: 130 GB frozen weights alone.
- QLoRA: NF4 weights about 33 GB + constants after Double Quantization about 1 GB + small adapters/gradients/Adam + activations in the rest = fits in one 48 GB GPU.
- 7B/8B models can be fine-tuned on a single consumer (gaming) GPU, which made QLoRA popular.

### Code (transformers + peft + bitsandbytes)
```python
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,                      # base weights in 4-bit
    bnb_4bit_quant_type="nf4",              # Trick 1
    bnb_4bit_use_double_quant=True,         # Trick 2
    bnb_4bit_compute_dtype=torch.bfloat16,  # dequantize to 16-bit for math
)
model = prepare_model_for_kbit_training(model)
lora_config = LoraConfig(r=16, lora_alpha=32,
    target_modules=["q_proj","k_proj","v_proj","o_proj"],
    lora_dropout=0.05, task_type="CAUSAL_LM")
model = get_peft_model(model, lora_config)
args = TrainingArguments(output_dir="qlora-output",
    optim="paged_adamw_8bit",   # Trick 3
    per_device_train_batch_size=4, learning_rate=2e-4)
```
- `prepare_model_for_kbit_training` readies the 4-bit model (e.g. keeps some small parts in higher precision); `r` is the rank; `target_modules` picks which matrices get adapters (attention layers); `print_trainable_parameters()` shows a tiny trainable percentage.
- Save only the adapters at the end (a few hundred MB or less); base model unchanged.

### Full fine-tuning vs LoRA vs QLoRA
| Point | Full | LoRA | QLoRA |
|---|---|---|---|
| Trained weights | All | Small adapters | Small adapters |
| Base format | 16-bit | 16-bit, frozen | 4-bit NF4, frozen |
| GPU memory | Very high | Medium | Low |
| GPUs for 65B | Many | Several | One 48 GB |
| Speed | Normal | Fast | A bit slower (dequantizing) |
| Output saved | Full new model | Small adapter file | Small adapter file |
| Quality | Best possible | Close to full | Close to full (per paper) |

## Diagram(s)

### Layer computation in QLoRA
```mermaid
flowchart TD
I["Input"] --> W["Frozen W<br/>4-bit NF4 to 16-bit"]
I --> AD["Adapter B x A<br/>16-bit, trainable"]
W --> S["Add"]
AD --> S
S --> O["Output"]
```

### Memory shrinking pipeline for a 65B model
```mermaid
flowchart LR
A["Full 16-bit<br/>780 GB or more"] -->|"LoRA: train adapters only"| B["Frozen 16-bit base<br/>130 GB"]
B -->|"4-bit NF4"| C["About 33 GB"]
C -->|"Double Quantization<br/>and paged optimizer"| D["Fits one 48 GB GPU"]
```

## Trade-offs & Pitfalls
Works well: one GPU or small budget; teaching a new style, format, or domain (support chats, coding style); many adapters for many tasks on one base model (swap small adapter files).

Limits:
- Slower per step than 16-bit LoRA because weights are dequantized again and again.
- 4-bit rounding loses a little detail; NF4 is very close to 16-bit but not identical.
- Low-rank adapters cannot add huge amounts of new knowledge; for deep changes full fine-tuning is stronger.

FAQ
- Does QLoRA reduce quality? Only a little; paper shows quality very close to 16-bit fine-tuning.
- 7B on a gaming GPU? Yes; 4-bit base plus small adapters fits.
- Slower than LoRA? Yes, a bit, due to repeated dequantization; the trade is far less memory.
- What is saved? Only the adapters.
- Libraries? transformers (load model), peft (adapters), bitsandbytes (4-bit); paged optimizer set in training args.

## Key Takeaways
- QLoRA = 4-bit frozen base model + trainable 16-bit LoRA adapters.
- Full fine-tuning costs about 12-16 bytes per weight (780 GB for 65B); LoRA removes gradient/optimizer cost but the 16-bit base is still 130 GB.
- NF4 spaces 16 levels by the bell curve of weights, with block-wise (64) scaling constants.
- Double Quantization shrinks constants from 0.5 to about 0.127 bits per weight (about 3 GB saved at 65B).
- Paged optimizers spill optimizer states to CPU RAM to avoid out-of-memory crashes.
- Weights are dequantized to BFloat16 just for the math; only adapters get updated.
- 65B fits one 48 GB GPU; a 7B/8B fits a consumer GPU; cost is slightly slower steps and slight precision loss.
