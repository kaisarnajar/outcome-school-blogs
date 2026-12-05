# What is a graph neural network?

> **Step 2: Deep Learning and Neural Networks** · ⏱️ 11 min read · [Read original](https://outcomeschool.com/blog/graph-neural-network-gnn)

## TL;DR
A Graph Neural Network (GNN) learns directly from a graph, using both node features and the edges between nodes. It works by message passing: every node collects information from its neighbors, combines it with its own, and repeats for a few rounds. It suits any problem where connections carry meaning.

## Key Concepts
- **Graph** — a collection of dots and lines joining some of them (friends example: people are dots, friendships are lines).
- **Node** — one thing in the graph (a dot). **Edge** — a connection between two nodes (a line). Nodes are things, edges are connections.
- **Node features** — information a node carries about itself (for a person: age, city, hobby).
- **Neighbor** — a node directly connected by an edge (Amit's neighbors: Riya and John).
- **Message passing** — nodes send information to neighbors, receive from neighbors, then update themselves.

## How It Works

### Why normal models fail on graphs
- Normal models expect a neat table or fixed grid (a photo is a pixel grid, a sentence is a line of words), see CNNs.
- A graph has no fixed shape, order, or size: one node may have 2 connections, another 10 (in the example, node D has four, node F one).
- Connections carry meaning (who someone is friends with says a lot about them), and a normal model would throw them away.

### Core idea
To understand a node, look at the node and its neighbors, just as knowing a person's friends helps understand them.

### Message passing, step by step
1. Every node starts with its own features (a small note about itself).
2. Each node sends a copy of its note to all neighbors, and so receives notes from them.
3. Each node combines the received notes, commonly by averaging so no single neighbor dominates.
4. Each node mixes its own note with the combined neighbor note to make an updated note. This mixing uses the learnable part of the network.
5. Repeat steps 2 to 4 for a few rounds. Notes get richer as they carry information from farther away.

### Reach grows per round
- Round 0: A knows only itself.
- Round 1: A knows itself and its neighbors.
- Round 2: also neighbors of neighbors.
- Example chain X-B-A-C-Y: in round 2, A gets information from X and Y though not directly connected. Information travels one edge per round, so the connection shape decides how information flows.

### Numeric example
Chain A=2, B=4, C=6. Rule: new value = average of self and neighbors.
- A: avg(2, 4) = 3
- B: avg(4, 2, 6) = 4
- C: avg(6, 4) = 5

Result: A=3, B=4, C=5 (A moved from 2 to 3 because of B, C from 6 to 5 because of B). In a real GNN, values are lists of numbers and the mixing uses weights learned from data, but the idea is the same.

### Where it is used
- Social networks: suggest people you may know.
- Online shopping: recommend products from what similar users bought.
- Maps and navigation: intersections are nodes, roads are edges, predict travel time.
- Medicine: molecule as a graph of atoms and bonds, predict drug behavior.
- Fraud detection: accounts and transactions form a graph, spot suspicious patterns.

Common thread: the connections matter.

## Diagram(s)

### Message passing on one node
```mermaid
flowchart TD
    B["Neighbor B"] -->|"message"| A["Node A"]
    C["Neighbor C"] -->|"message"| A
    A --> M["Combine: own info + info from B + info from C"]
    M --> N["New richer A"]
```

### Information spread across rounds
```mermaid
flowchart LR
    X["X"] --- B["B"] --- A["A"] --- C["C"] --- Y["Y"]
```

## Trade-offs & Pitfalls
- The blog frames no formal limitations. Practical points it implies: use only a few rounds (each round extends reach by one edge), and average neighbor messages so nodes with many neighbors do not let one neighbor dominate.

## FAQ
- GNN vs normal neural network? → Normal models need fixed table or grid shapes and discard connections, a GNN uses node features and edges directly.
- How many rounds? → A few. One round reaches direct neighbors, two reach neighbors of neighbors, each extra round adds one step.
- Different numbers of neighbors? → Yes, each node combines all received messages (for example by averaging).
- What does it learn? → The weights that mix a node's own information with the combined neighbor information.

## Key Takeaways
- A graph is nodes (things) plus edges (connections), and nodes can carry features.
- Graphs have no fixed shape, so tables and grids models cannot handle them.
- A GNN learns from both node features and graph structure.
- Message passing: collect from neighbors, combine (often average), mix with own info using learned weights.
- Each round extends a node's view by one edge, so repeating gives wider context.
- Use GNNs where connections matter: social, recommendation, maps, molecules, fraud.
