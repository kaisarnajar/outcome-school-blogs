# How does NeRF (Neural Radiance Fields) work?

> **Step 15: Multimodal AI and Generative Models** · ⏱️ 17 min read · [Read original](https://outcomeschool.com/blog/neural-radiance-fields-nerf)

## TL;DR
NeRF learns a full 3D scene from a few 2D photos by storing the scene inside a neural network: given a 3D point and a viewing direction, it returns a color and a density. Images are made by shooting a ray per pixel, sampling points along it, and mixing their colors by density (volume rendering). The network trains by matching its rendered views to the real photos.

## Key Concepts
- **NeRF** — Neural Radiance Field: learns a 3D scene from flat photos and renders it from any angle, even unseen ones.
- **Radiance field** — Radiance = light and color from a point; field = a value at every point in space (like temperature in a room). So: color and light at every point of the 3D space.
- **MLP** — Multi-Layer Perceptron: stack of layers, each transforming numbers; the learned numbers hold the whole scene.
- **5D input** — position (x, y, z; 3 numbers) + viewing direction (2 numbers).
- **Outputs** — color (RGB) and density (sigma: how solid/full a point is).
- **Volume rendering** — build a 2D image by looking through a 3D space full of color and density (like a flashlight through fog).
- **Ray** — straight line from camera through a pixel into the scene.
- **Sampling** — choosing a limited number of points along a ray.
- **Loss** — number measuring how wrong the render is vs the real photo.
- **Backpropagation** — works out which parameters to change, and in which direction, to reduce loss.
- **Positional encoding** — expand each input number into many sine/cosine wave values at different scales.

## How It Works

### The problem
A photo is a flat grid of pixels; depth is lost (what is behind, how far). Older methods built triangle meshes (digital sculpture): rough, missed fine detail, struggled with glass, smoke, thin hair. NeRF stores the scene as a function instead: ask about any 3D point plus a direction, get color and solidity.

### 5D input and two outputs
- Direction is included because surfaces look different from different angles (shiny car door: bright white from one angle, dark blue from another). This captures shiny/reflective effects.
- Density examples: hard wooden table = high; empty air = zero; light fog = small. It answers "is something here, and how much".
- In original NeRF, density depends only on position; direction affects only color. So shape is consistent from every angle while color changes with angle.

### Building an image (volume rendering)
1. **Rays**: one per pixel. 800 x 600 image = 480,000 rays.
2. **Sample** points along each ray (e.g. 64, from near to far). Each point plus ray direction gives a 5D input; the network returns 64 colors and 64 densities.
3. **Mix** into one color, walking near to far: high-density points matter more; once the ray hits something solid, points behind are hidden and contribute less. Weighted addition based on density, fully math so it is learnable. Example: empty air adds nothing, then a red apple (high density) gets a big weight, points behind add almost nothing -> final pixel is red.
4. Repeat for every pixel to get the image.

### Training
Initially the network gives random answers. Photos with known camera positions are the data.
1. Render the view of a real photo with the current network.
2. Compare pixel by pixel to the real photo -> loss (see L1/L2 loss).
3. Update parameters via backpropagation to reduce loss.
4. Repeat many thousands of times across all photos until loss is tiny; then new views look correct and sharp.
NeRF learns the scene only by trying to match the given photos.

### Positional encoding
Plain networks on raw position numbers learn smooth, soft output: blurry, washed-out images, lost edges and fine texture. Encoding each number with sine/cosine waves gives the same position at many scales (zoomed out to zoomed in), so the network captures both big shapes and tiny details, giving crisp images.

### Where it is used
- Capturing real objects/places in 3D from a phone camera (online shopping product spin).
- Movies and games: recreate real sets, move the camera freely.
- VR/AR: step inside a previously captured place.
- Maps and real estate: 3D walkthrough from a few photos.

## Diagram(s)

### Full NeRF flow
```mermaid
flowchart TD
    A["Real photos<br/>(known camera positions)"] --> B["Send rays<br/>(one per pixel)"]
    B --> C["Sample points along each ray"]
    C --> D["5D input<br/>(position + direction)"]
    D --> E["Positional encoding"]
    E --> F["Neural network (MLP)"]
    F --> G["Color + density per point"]
    G --> H["Volume rendering<br/>(mix along the ray)"]
    H --> I["Rendered image"]
    I --> J["Compare with real photo -> loss"]
    J --> K["Update network<br/>(backpropagation)"]
    K -->|"repeat until loss is small"| B
    K --> L["Trained NeRF<br/>render any new view"]
```

### One ray
```mermaid
flowchart LR
    CAM["Camera"] --> P1["Point 1<br/>air, density 0"] --> P2["Point 2<br/>air, density 0"] --> P3["Point 3<br/>apple, high density"] --> P4["Points behind<br/>hidden"]
    P3 --> OUT["Pixel color: red"]
```

## Trade-offs & Pitfalls
- Heavy training: original NeRF needed about one to two days on a strong GPU for one scene.
- Slow rendering in the original (many points and network runs per pixel); newer methods are much faster but the basic idea stays heavy.
- One scene per network: a NeRF trained on a statue cannot draw a car; train afresh per scene.
- Needs good photos with known camera positions; blur or wrong positions hurt results.
- Choose NeRF when you want high-quality 3D from real photos and can spare training time.

## Key Takeaways
- NeRF stores a scene as a function: (position, direction) -> (color, density).
- Input is 5D: 3 numbers for position, 2 for direction.
- Density depends only on position; color also depends on direction (captures reflections).
- Volume rendering: ray per pixel, sample points, density-weighted mix with occlusion.
- Training minimizes loss between rendered and real photos using backpropagation.
- Positional encoding (sine/cosine) is needed for sharp detail.
- Limits: slow training, per-scene networks, need accurate camera poses.
