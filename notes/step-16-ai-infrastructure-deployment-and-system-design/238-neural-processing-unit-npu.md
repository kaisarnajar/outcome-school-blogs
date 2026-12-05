# How does an NPU work?

> **Step 16: AI Infrastructure, Deployment, and System Design** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/neural-processing-unit-npu)

## TL;DR
An NPU (Neural Processing Unit) is a specialist chip that runs neural networks fast and with very little power. It packs thousands of MAC (multiply-and-accumulate) units into a grid (systolic array), keeps data in small on-chip memory, and uses small 8-bit numbers. This makes on-device AI on phones and laptops quick, cool, and battery friendly.

## Key Concepts
- **NPU** — chip made for one main job: running neural networks (face unlock, voice assistants, photo cleanup, LLMs).
- **Weight** — a number learned during training that decides what the model pays attention to.
- **MAC** — Multiply + Accumulate: multiply two numbers and add the result to a running total. The most important operation in AI.
- **CPU** — general-purpose, a few cores (typically 4 to 16), one task after another.
- **GPU** — thousands of small cores, many calculations in parallel.
- **MAC unit** — one small unit in the NPU doing a single multiply-accumulate.
- **Systolic array** — MAC units in a chessboard-like grid, pumping numbers through in a steady rhythm (like a heart).
- **On-chip memory (SRAM)** — small fast memory beside the MAC grid. **RAM** — large main memory, slow and power hungry to reach.
- **Quantization** — turning big precise numbers into smaller, simpler ones that are good enough.

## How It Works

### Why an NPU
Face unlock needs a lot of math in under a second. A normal chip can do it but is slow, drains the battery, and heats the phone. The NPU does the same work much faster, using far less battery, staying cool.

### What a model does inside
An image is a grid of pixel numbers passed through many layers, each changing the numbers using weights. Most work is one thing repeated millions or billions of times: multiply by weights, add results.

### Multiply and add
Inputs 2, 3, 4 with weights 5, 6, 7:

```
(2 * 5) + (3 * 6) + (4 * 7) = 10 + 18 + 28 = 56
```

That is three MAC operations. A real model needs billions for one answer. Goal of AI hardware: maximum MACs, minimum power (see matrix multiplication in neural networks).

### How each chip does it
- **CPU** — few cores, small batches in sequence. Like emptying a pool with a bucket: good bucket, huge pool.
- **GPU** — thousands of cores doing MACs at the same moment (thousands of buckets). Most large data-center AI runs on GPUs. But it is a general parallel machine, spending extra power and steps moving data and managing cores, so it drains a phone battery.
- **NPU** — designed mainly for MACs and the few other operations neural networks need. No weight of running apps or drawing games. Tiny multiply-and-add machines packed close and all working at once: same math as a GPU but shaped for it, so high speed with far less power.

### MAC grid (systolic array)
Weights stay in place inside each MAC unit. Inputs flow in from the side. Each unit multiplies the input by its stored weight, adds to a running total, passes the input right and the total down. Once the grid is full, every unit is busy at once. A 256 by 256 grid does over 65,000 MACs per clock tick.

### Keeping data close
- Moving data from RAM often costs far more energy than the math itself (cooking analogy: ingredients next to the stove versus another room).
- The NPU puts small fast SRAM next to the MAC grid. Weights are loaded once and reused many times where they sit, inputs are reused as they pass between units. RAM is touched as little as possible.
- This is a main reason NPUs beat CPUs and GPUs on power for on-device AI.

### Saving power (three tricks)
1. Less data movement by keeping data close.
2. Smaller numbers: CPUs use precise 32-bit numbers, NPUs often use 8-bit (quantization). Less memory, faster movement, less power, and the answer is usually still right (faces, voices).
3. Focus: no extra parts for apps or games, most area is AI math.

### Walkthrough (cat in a photo)
1. Camera photo becomes a grid of pixel numbers.
2. Phone sends numbers and model weights to the NPU.
3. NPU loads weights into on-chip memory next to the MAC grid.
4. Inputs flow into the systolic array from the side.
5. Each MAC unit multiplies, adds to the running total, passes the number forward.
6. Thousands of units work together, layer after layer, in 8-bit numbers.
7. Final numbers come out, the highest points to the answer.
8. Result: "This is a cat", quickly with little battery.

### CPU vs GPU vs NPU
| Point | CPU | GPU | NPU |
|---|---|---|---|
| Main job | Run everything, general tasks | Graphics and heavy parallel math | Run AI neural networks |
| Workers | A few cores | Thousands of cores | Thousands of MAC units in a grid |
| Style | One after another, fast per step | Many tasks in parallel | AI math only, steady flow |
| Power for AI | High | Medium to high | Low |
| Best for | App logic, operating system | Big AI in data centers, gaming | On-device AI on phones and laptops |

A modern phone uses all three: CPU runs the app, GPU draws the screen, AI tasks are often handed to the NPU. (An LPU is another AI chip, built to run LLMs and produce text as fast as possible, covered in a separate blog.)

### Real-life uses
Face unlock matching, offline voice assistant speech models, camera background removal and sharpening, running an LLM locally on a laptop without sending words to a server.

## Diagram(s)

### Systolic array data flow
```mermaid
flowchart LR
    IN["Inputs flow in"] --> M1["MAC unit<br/>(stored weight)"]
    M1 -->|"input passes right"| M2["MAC unit<br/>(stored weight)"]
    M1 -->|"running total passes down"| M3["MAC unit below"]
    M2 -->|"running total passes down"| M4["MAC unit below"]
    M3 --> OUT["Results flow out"]
    M4 --> OUT
```

### NPU memory layout
```mermaid
flowchart TD
    R["Far away RAM<br/>(large but slow)"] -->|"fetch once, reuse"| S["On-chip memory (SRAM)"]
    S --> G["MAC grid (the math)"]
    G --> O["Answer"]
```

## Trade-offs & Pitfalls
- CPU: fast per step but too few workers for billions of MACs.
- GPU: great parallel speed (and the choice for data-center AI), but general purpose, so extra power for data movement and core management, heavy on phone batteries.
- NPU: very efficient, but specialized for neural network math, so it is not a general worker and does not replace the CPU or GPU. Best for on-device AI, not large data-center models.
- 8-bit quantization trades precision for efficiency, acceptable because models often need only rough numbers.

## FAQ
- Does an NPU replace CPU and GPU? → No, all three work together, the NPU takes AI tasks.
- Why 8-bit instead of 32-bit? → Models rarely need that precision, smaller numbers save memory, time, power.
- Can an NPU run an LLM? → Yes, locally on a laptop, since an LLM is a neural network.
- Do data-center models run on NPUs? → Mostly no, they run on GPUs, NPUs target phones and laptops.

## Key Takeaways
- The core AI operation is MAC: multiply by weights, accumulate the sum, repeated billions of times.
- CPU has a few cores, GPU thousands of parallel cores, NPU a grid of thousands of dedicated MAC units.
- A systolic array keeps weights in place and pumps inputs and partial sums through, keeping every MAC unit busy.
- Moving data from RAM often costs more energy than the math, so the NPU uses nearby SRAM and reuses data.
- Quantization (8-bit instead of 32-bit) plus focus and less data movement give the power savings.
- NPUs complement CPUs and GPUs, and shine for on-device AI such as face unlock, voice, photo cleanup, local LLMs.
