# How does deepfake detection spot AI-generated video?

> **Step 15: Multimodal AI and Generative Models** · ⏱️ 16 min read · [Read original](https://outcomeschool.com/blog/deepfake-detection)

## TL;DR
Deepfake detection finds out whether a video is real or computer-made by hunting for tiny mistakes the generator leaves behind: odd faces and blinking, mismatched lighting, blurry blend edges, lips out of sync with sound, missing heartbeat signal, and hidden AI artifacts. A detector is a deep learning model trained on labeled real and fake videos, and it outputs a verdict with a confidence score. It is an ongoing arms race.

## Key Concepts
- **Deepfake** — Deep + Fake: a fake video/image made with deep learning (face swap, or making a person say words they never said). The generator studies thousands of face photos to learn every angle and expression (see GANs).
- **Boundary** — edge where a pasted face meets the original head (jaw, hairline, neck).
- **Audio-visual mismatch** — lip shapes and sound do not agree (e.g. "p" or "b" needs closed lips; "ee" stretches them).
- **rPPG** — remote photoplethysmography: reading tiny skin color changes caused by blood flow to estimate heartbeat from video.
- **Artifact** — small flaw or repeating pattern left by the generating process; invisible to eyes, like a printer's faint line on every page.
- **Frame** — single still picture of a video.
- **Confidence score** — number showing how sure the model is (e.g. fake, 95 percent).
- **Generalization** — working well on new fakes (new tools) not seen in training.

## How It Works

### Why it matters
Fakes can show a leader saying things never said, spread lies fast, damage reputations, trick banks or relatives into sending money. We can no longer trust our eyes.

### Core idea
Like a forged signature: big shape right, tiny details wrong (pen pressure, letter shape). The generator copies the big picture but leaves tiny mistakes; the detector hunts for them.

### The six clues
1. **Faces and blinking** — real faces have constant tiny natural movement; fakes look stiff or too smooth. Early deepfakes barely blinked because training photos mostly had open eyes; detectors counted blinks. Newer fakes fixed blinking, but blurry teeth, odd eye edges, mismatched earrings remain.
2. **Lighting and shadows** — light follows rules (lamp on left: left bright, shadow right). A pasted face may be lit from the left while the scene is lit from the right. Detector measures brightness of face vs body and background.
3. **Face-edge blending** — a cut-and-paste leaves a faint line (skin tone or texture change) around jaw, hairline, neck. Detector zooms in on edges and compares face skin tone with neck.
4. **Lips vs sound** — words changed but lip movement does not match; detector checks each sound has the right lip shape at the right moment.
5. **Hidden heartbeat** — real skin shows a steady rPPG signal; fakes often lose it (generator never trained to copy it), or the signal is messy and inconsistent across the face.
6. **AI fingerprints** — generators place pixels in a not-perfectly-natural way, leaving a repeating invisible pattern. Different AI tools leave different artifacts. Detectors view the picture in a special way to make them stand out; flags that it was likely not captured by a real camera.

### Training a detector
Collect many real videos (label "real") and fake videos (label "fake"), feed into a deep learning model, which learns edges, lighting, blinking, artifacts on its own. On a new video it returns a verdict plus confidence score.

### Walkthrough
1. Find the face in each frame.
2. Check stiff movement, blinking, odd teeth/eyes.
3. Check lighting and shadows vs scene.
4. Zoom on jaw/hairline edges for a faint border.
5. Compare lips with sound.
6. Read skin for natural heartbeat.
7. Search pixels for AI artifacts.
8. Combine clues into a final answer with confidence.
In practice many detectors are one trained model learning several clues together. One clue can be wrong; many together give a strong answer.

### Where it is used
- Social media: find and label fakes before they spread.
- News organizations: verify video before reporting.
- Banks: face login must be a live person, not a deepfake held to the camera.
- Courts and police: video as evidence.
- Phone/video call apps: trust the person on the other side.

## Diagram(s)

### Detector pipeline
```mermaid
flowchart TD
    V["Suspicious video"] --> F["Find the face in each frame"]
    F --> C1["Stiff face / blinking"]
    F --> C2["Lighting mismatch"]
    F --> C3["Edge / border check"]
    F --> C4["Lips vs sound"]
    F --> C5["Hidden heartbeat (rPPG)"]
    F --> C6["AI artifacts"]
    C1 --> S["Add up all the clues"]
    C2 --> S
    C3 --> S
    C4 --> S
    C5 --> S
    C6 --> S
    S --> R["Verdict + confidence<br/>e.g. fake, 95 percent sure"]
```

### Arms race
```mermaid
flowchart LR
    A["Detectors learn to catch a flaw"] --> B["Makers fix that flaw"]
    B --> C["New deepfakes evade old detectors"]
    C --> A
```

## Trade-offs & Pitfalls
- It is an arms race: when detectors caught missing blinks, makers taught tools to blink; some newer deepfakes even carry a heartbeat-like signal from the original video. A detector that works today can fail next year.
- Generalization: a detector trained only on fakes from older tools can miss fakes from brand-new tools.
- Never rely on one clue (e.g. blinking alone); combine many.
- Detection is never finished; detectors must keep learning.

## Key Takeaways
- Deepfake = deep learning-made fake video; detection exploits tiny leftover mistakes.
- Six clues: face/blinking, lighting, edge blending, lip-sync, heartbeat (rPPG), AI artifacts.
- Detectors are trained on labeled real vs fake videos and output a confidence score.
- Many clues combined beat any single clue; often one model learns them jointly.
- Generalization to unseen generators is the core weakness.
- Used by social platforms, newsrooms, banks, courts, and video call apps.
