# What are Vision-Language-Action (VLA) Models and How Do They Work?

> **Step 15: Multimodal AI and Generative Models** · ⏱️ 15 min read · [Read original](https://outcomeschool.com/blog/vision-language-action-model-vla)

## TL;DR
A VLA takes robot camera images plus a language instruction and directly outputs robot actions. Most start from a pretrained VLM (internet knowledge) and learn to turn understanding into movements, run in a look-act loop. Early VLAs (RT-2, OpenVLA) emit actions as tokens; newer ones (pi0) use action chunking and a flow-matching action expert for fast, smooth control. Robot data scarcity and safety are the main challenges.

## Key Concepts
- **VLA** — Vision-Language-Action model: camera image + instruction in, robot actions out.
- **Gripper** — the robot's hand; opens and closes.
- **Action** — for a simple arm, 7 numbers: 3 hand translation (forward/back, left/right, up/down), 3 rotation, 1 gripper (open/closed). Meaning and units depend on the robot.
- **Bins** — equal slices of an action number's range, each mapped to a token.
- **Action chunking** — predict many future actions at once.
- **Action expert** — smaller network producing continuous actions (often diffusion or flow matching).
- **Teleoperation** — a person controls the robot remotely (game controller or VR headset) to record demonstrations.
- **Imitation learning** — learn by copying the person's actions.
- **Episode** — one full recording of a robot doing a task start to end.
- **Embodiment** — the robot's body.

## How It Works

### Before VLAs
Factory robots use exact scripted steps (move to A, close gripper, move to B, open); fine when the scene never changes. A home robot told "Put the red cup in the sink" must understand the sentence, find a never-seen cup, plan the arm movement and avoid collisions. Rules for every cup, kitchen and sentence are impossible, so we need a robot that sees, understands language and decides its own movements.

### LLM -> VLM -> VLA
| Model | Input | Output |
|---|---|---|
| LLM | Text | Text |
| VLM | Image + text | Text |
| VLA | Image + text | Robot actions |

The VLM already knows cups, "red", sinks; the VLA reuses this and learns one extra skill: understanding to movement.

### The control loop
1. Camera image goes through a vision encoder into image tokens.
2. Instruction becomes text tokens.
3. Both go into the main model (usually an LLM) which understands scene and instruction together.
4. It outputs the next action (7 numbers).
5. Robot performs it, camera takes a new image, repeat.

The loop lets it correct small mistakes. A full task can be hundreds of actions, many per second.

### Actions as tokens (RT-2, Google DeepMind, 2023)
RT-2 popularized the name VLA. Trick: turn each action number into a token.
1. Take the range of one number (e.g. -1.0 to +1.0).
2. Divide into 256 bins numbered 0 to 255.
3. Replace each number by its bin; each bin is a special token.
4. Convert bins back to real numbers for the robot.

Worked example for +0.02: bin width 2.0 / 256 = 0.0078125; distance from -1.0 is 1.02; 1.02 / 0.0078125 = 130.56, drop decimals gives bin 130. The 7-number example gives tokens `130 126 131 128 128 140 255`: 0.00 maps to the middle bin 128; 1.0 is the top, bin 255.

No new structure is needed for the LLM, so internet knowledge transfers: told "pick up the extinct animal", RT-2 picked a toy dinosaur though training data never had it. OpenVLA (open source, 7B parameters) uses the same idea.

### Faster and smoother actions
Token approach problems:
- **Slow** — tokens generated one at a time (7 steps per action), big LLMs give only a few actions per second; tasks like folding a shirt need many.
- **Rough** — bins give staircase steps, bad for delicate tasks.

Fixes:
- **Action chunking** (e.g. next 50 actions at once) — robot executes them while the model works on the next chunk; model runs far less often.
- **Action expert** — the LLM passes its understanding to a smaller network producing smooth continuous values, often via diffusion or flow matching (start from random numbers and refine step by step).

Example: pi0 (Physical Intelligence, 2024) uses a flow-matching action expert, up to 50 actions per second, demos include folding laundry and clearing a table. Pattern: big model "thinks", small fast part "moves".

### Training
1. **Start with a VLM** pretrained on internet images and text (objects, colors, places, language).
2. **Robot demonstrations** via teleoperation; record image, instruction and the person's action at each moment; train the VLA to predict the action (imitation learning).

Data is the biggest challenge: robot data is rare and slow (hours of human control for a small set). The Open X-Embodiment dataset pools data from over 20 robots and many labs; OpenVLA learned from about 970,000 episodes. Some VLAs (RT-2) keep co-training on normal image-text data to avoid forgetting internet knowledge.

## Diagram(s)

### VLA control loop
```mermaid
flowchart TD
    A["Camera image"] --> B["Vision encoder<br/>image tokens"]
    C["Instruction"] --> D["Text tokens"]
    B --> E["LLM (VLM backbone)"]
    D --> E
    E --> F["Action: 7 numbers"]
    F --> G["Robot moves arm"]
    G --> H["New camera image"]
    H --> B
```

### Action tokenization vs action expert
```mermaid
flowchart LR
    L["LLM understanding"] --> T["Tokens path:<br/>256 bins per number<br/>slow and stepwise"]
    L --> X["Expert path:<br/>action expert<br/>diffusion or flow matching"]
    X --> K["Action chunk<br/>smooth, fast"]
    T --> R["Robot actions"]
    K --> R
```

## Trade-offs & Pitfalls
Advantages: plain-language instructions with no per-task code; better on new objects/places via internet knowledge; one model learns many tasks and learns from many robot types.

Disadvantages:
- Robot data rare and costly.
- Big models slow, robots need fast reactions.
- Errors accumulate over long tasks; the robot can drift into unseen situations and not recover.
- Safety critical: wrong action can break things or hurt people.
- Lab success does not guarantee success in real homes (light, objects, layout differ).
- Testing is hard; cannot test on millions of examples quickly like LLMs.

Related: World Models let a robot imagine results of movements before acting.

## FAQ
- VLA same as VLM? -> No; VLA outputs actions, but most start from a VLM.
- Why 256 bins? -> Lets every action number be a token with no new structure.
- Unseen objects? -> To some extent, via VLM knowledge (toy dinosaur example).
- Why is data the challenge? -> Robot demos are rare and slow; hence Open X-Embodiment.

## Key Takeaways
- VLA = VLM that outputs robot actions instead of words.
- One action is typically 7 numbers (3 move, 3 rotate, 1 gripper); the model loops look, act, look.
- RT-2 bins each number into 256 tokens (e.g. +0.02 maps to bin 130).
- Tokenized actions are slow and staircase-rough; fix with action chunking and an action expert (diffusion or flow matching, e.g. pi0 at 50 Hz).
- Training: pretrained VLM, then imitation learning on teleoperated demonstrations (Open X-Embodiment, OpenVLA on about 970k episodes).
- Main limits: scarce data, latency, compounding errors, safety, hard testing.
