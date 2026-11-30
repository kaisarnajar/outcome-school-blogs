# How does Hierarchical Clustering work?

> **Step 1: Machine Learning Foundations** · ⏱️ 8 min read · [Read original](https://outcomeschool.com/blog/hierarchical-clustering)

## TL;DR
Hierarchical clustering builds groups step by step and arranges them in a tree (a dendrogram) that goes from small groups to one big group. Bottom-up, it repeatedly merges the two closest groups. We then cut the tree at a chosen height to get the clusters, so the number of clusters need not be decided in advance.

## Key Concepts
- **Clustering** — grouping similar items without anyone giving the groups in advance.
- **Hierarchical clustering** — builds a tree of groups, showing how groups connect at every level (not just flat groups).
- **Bottom-up (agglomerative)** — each item starts as its own group; keep merging the closest groups until one is left. The common, most used way.
- **Top-down** — start with one big group, keep splitting into smaller groups.
- **Dendrogram** — tree drawing of all merges; the height of a join = how far apart the two groups were when merged (low = very similar, high = very different).
- **Linkage** — the rule for measuring distance between two groups with many points.
- **Cut** — a horizontal line across the dendrogram; each branch it crosses becomes one cluster.

## How It Works

### Step-by-step merging (example)
Five points on a line: A=1, B=2, C=5, D=6, E=12. Distance between groups = farthest points (complete linkage).
1. Every point is its own group: A, B, C, D, E.
2. Closest pairs: A-B (1 apart) and C-D (1 apart). Merge A and B into (AB).
3. C and D are 1 apart, closest. Merge into (CD).
4. (AB) vs (CD): farthest points 1 and 6, distance 5. (CD) vs E: 5 and 12, distance 7. Closest is (AB)-(CD), merge into (ABCD).
5. Only E (at 12) is left; farthest point in (ABCD) is A at 1, distance 11. Merge into (ABCDE).

Pattern: always merge the two closest groups until everything is one. Close points join early, far points join late.

### The dendrogram
- A-B join at height 1; C-D join at height 1.
- (AB) and (CD) join at height 5 (farther apart).
- E joins at the top, height 11 (far from everyone).
- So it tells not just the groups but how close or far each group is from the others.

### Linkage: distance between clusters
| Linkage | Distance between two groups |
|---|---|
| Single | gap between the two closest points (one from each group) |
| Complete | gap between the two farthest points (used in the example) |
| Average | average gap over all cross-group pairs of points |

Each gives slightly different shaped clusters; pick what fits the data. No single best linkage.

### Cutting the tree
- The tree ends in one big group, but we usually want a few groups: cut with a horizontal line at some height.
- Cut at height 3 (between 1 and 5): crosses the (AB) stem, the (CD) stem and E's line, giving 3 clusters: (AB), (CD), (E).
- Cut lower gives more clusters; cut higher gives fewer.
- Big advantage: no need to fix the number of clusters in advance; build the whole tree, then choose where to cut. (Contrast: K-Means chooses K up front.)

## Diagram(s)

### Dendrogram of the example, cut at height 3
```mermaid
flowchart TD
    R["ABCDE<br/>height 11"] --> M["ABCD<br/>height 5"]
    R --> E["E"]
    M --> AB["AB<br/>height 1"]
    M --> CD["CD<br/>height 1"]
    AB --> A["A"]
    AB --> B["B"]
    CD --> C["C"]
    CD --> D["D"]
    CUT["Cut at height 3<br/>gives 3 clusters"] -.-> AB
    CUT -.-> CD
    CUT -.-> E
```

## Trade-offs & Pitfalls
- Result depends on the linkage choice; different linkages give different cluster shapes.
- Cutting too low gives too many clusters, too high gives too few; the cut height is the choice we make.

## Key Takeaways
- Hierarchical clustering produces a tree of clusters, not just flat groups.
- Bottom-up merges the closest two groups repeatedly; top-down splits one big group. Bottom-up is the common one.
- Dendrogram join height = distance between groups at merge time.
- Linkage (single, complete, average) defines group-to-group distance and shapes the clusters.
- Cut the dendrogram horizontally: lower cut = more clusters, higher cut = fewer.
- No need to choose the number of clusters beforehand, unlike K-Means.
