---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Simon J. D. Prince, Understanding Deep Learning (MIT Press, 2023/2026), Chapter 13"
  - "Kipf & Welling (2016) — Semi-Supervised Classification with Graph Convolutional Networks"
  - "Veličković et al. (2017) — Graph Attention Networks"
related:
  - "[[AI/02_Atomic_Concepts/01_Foundations/CNNs_ResNets_Normalization_And_GNNs|CNNs, ResNets, normalization, and GNNs]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/Deep_Learning_And_Autograd|Deep learning and autograd]]"
  - "[[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention|03 — Transformers and self-attention]]"
tags:
  - ai
  - deep-learning
  - understanding-deep-learning
  - graph-neural-networks
  - gcn
  - gat
created: 2026-12-24
updated: 2026-12-24
---

# 04 — Graph neural networks

> Up: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning|Understanding Deep Learning]] · Theme: [[AI/01_Courses/Understanding_Deep_Learning/Understanding_Deep_Learning#Theme 2 — Generalization and modern architectures|02 — Generalization and modern architectures]] · Prev: [[AI/01_Courses/Understanding_Deep_Learning/02_Generalization_And_Modern_Architectures/03_Transformers_And_Self_Attention|03 — Transformers and self-attention]] · Next: [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/01_Generative_Models_GANs_And_Normalizing_Flows|01 — Generative models, GANs, and normalizing flows]]

> [!abstract] Abstract
> Graphs represent arbitrary pairwise relations among variable numbers of nodes, so graph neural networks must process variable topology, share parameters across nodes, and respect permutation symmetry [1]. Spatial graph convolutional networks update each node by aggregating transformed embeddings from its neighbors, giving permutation equivariance for node and edge outputs and permutation invariance after permutation-invariant pooling for graph-level outputs [1][2]. Variants replace summation with degree normalization, max pooling, attention-weighted aggregation, residual connections, or edge-graph updates to trade expressive power, stability, and cost [1][3]. Because many graph problems are transductive and involve a single enormous graph, training uses $k$-hop neighborhood sampling or graph partitioning, while depth is limited by neighbor expansion and over-smoothing [1].

**In one sentence:** A graph neural network is a permutation-equivariant message-passing architecture that updates node embeddings by aggregating information from graph neighbors with shared parameters, turning graph topology into a relational inductive bias.

**If you remember only one thing:** For a graph, the adjacency matrix defines who talks to whom; a GCN layer is $\mathbf{H}_{k+1} = a(\boldsymbol{\beta}_k\mathbf{1}^\top + \boldsymbol{\Omega}_k\mathbf{H}_k(\mathbf{A}+\mathbf{I}))$, and every design choice either changes how neighbors are weighted (sum, mean, Kipf normalization, attention) or changes what is combined (node, neighbors, edges).

> [!info] New to graph neural networks?
> Think of a group of friends where each person has a short profile (their node embedding). To update your own profile, you read your friends' profiles, combine them into a single summary (for example, average them), mix that summary with your current profile, and write down a new profile. Everyone does this simultaneously using the same rule, so it does not matter what order the friends are listed in the address book. After one round you know your friends; after two rounds you know friends-of-friends; after many rounds everyone's profile starts to look the same because information has mixed across the whole network — which is why graph networks cannot be stacked arbitrarily deep.

```mermaid
flowchart TD
    G["Graph: adjacency A + node embeddings X (+ edge embeddings E)"] --> L1["GCN layer 1: aggregate neighbors, combine with self, linear + activation"]
    L1 --> L2["GCN layer 2: larger receptive field (2-hop)"]
    L2 --> Tasks{"Task head"}
    Tasks --> Node["Node classification: per-node softmax"]
    Tasks --> Edge["Edge prediction: combine two node embeddings + sigmoid"]
    Tasks --> Graph["Graph classification: mean pool + linear + sigmoid/softmax"]
    L2 --> Sample["Large-graph training: neighborhood sampling or graph partitioning"]
```

*Figure 1: The GNN pipeline from graph representation to task heads, with large-graph batching strategies.*

## 1. Graph representation and adjacency algebra

A graph has $N$ nodes and $E$ edges. It is encoded by an adjacency matrix $\mathbf{A}\in\mathbb{R}^{N\times N}$ with $A_{mn}=1$ if node $m$ connects to node $n$ and $0$ otherwise, a node data matrix $\mathbf{X}\in\mathbb{R}^{D\times N}$ whose $n$-th column is node embedding $\mathbf{x}^{(n)}$, and optionally an edge embedding matrix $\mathbf{E}\in\mathbb{R}^{D_E\times E}$ [1]. For undirected graphs $\mathbf{A}$ is symmetric; large sparse graphs store edges as coordinate lists instead of dense matrices.

Pre-multiplying a one-hot vector for node $n$ by $\mathbf{A}$ extracts its neighbor indicator; applying $\mathbf{A}^L$ counts walks of length $L$ between nodes, and a nonzero entry in $\mathbf{A}^L$ implies graph distance at most $L$ [1]. Graph types include undirected, directed, heterogeneous multigraphs (knowledge graphs), geometric graphs from point clouds, and hierarchical graphs [1].

### 1.1 Permutation symmetry

Node indices are arbitrary. Permuting node indices by a permutation matrix $\mathbf{P}$ transforms the data and adjacency as $\mathbf{X}' = \mathbf{X}\mathbf{P}$ and $\mathbf{A}' = \mathbf{P}^\top \mathbf{A}\mathbf{P}$, while the underlying graph is unchanged [1]. Any equivariant GNN layer must satisfy

$$\mathbf{H}_{k+1}\mathbf{P} = F\!\left[\mathbf{H}_k\mathbf{P},\,\mathbf{P}^\top\mathbf{A}\mathbf{P};\,\phi_k\right].$$

- $\mathbf{P}$: permutation matrix with one $1$ per row and column.
- $\mathbf{H}_k$: $D\times N$ hidden node embeddings at layer $k$.
- Node-level and edge-level outputs should be equivariant; graph-level outputs should be invariant to node order.

*Table 1: Graph learning tasks, output shape, and loss [1].*

| Task | Output extends over | Example head | Loss |
|---|---|---|---|
| Graph-level classification/regression | Entire graph | Mean pool $\mathbf{H}_K\mathbf{1}/N$ then linear + sigmoid/softmax | BCE / cross-entropy / least squares |
| Node-level classification/regression | Each node | $\mathrm{sig}(\beta_K + \boldsymbol{\omega}_K \mathbf{h}_K^{(n)})$ per node | Per-node BCE / cross-entropy / least squares (labeled nodes only in transductive setting) |
| Edge prediction | Node pairs | $\mathrm{sig}(\mathbf{h}^{(m)\top}\mathbf{h}^{(n)})$ | BCE over present/absent edges |

> [!question]- Think first: Why is graph-level mean pooling invariant to node permutation while using a learning head on node embeddings is not enough by itself?
> **Solution:** For any permutation matrix $\mathbf{P}$, $\mathbf{H}\mathbf{P}\mathbf{1} = \mathbf{H}\mathbf{1}$ because $\mathbf{P}\mathbf{1}=\mathbf{1}$; summing or averaging columns ignores order. An arbitrary head applied to a fixed column index would depend on which node happened to sit in that column. Pooling produces a single order-free graph vector before the final head, guaranteeing permutation invariance as long as earlier layers are permutation-equivariant.

## 2. Graph convolutional networks

A GCN layer $F[\cdot]$ maps node embeddings and adjacency to new embeddings through $K$ layers: $\mathbf{H}_1 = F[\mathbf{X},\mathbf{A},\phi_0]$, $\mathbf{H}_{k+1}=F[\mathbf{H}_k,\mathbf{A},\phi_k]$ [1]. The spatial GCN layer first aggregates neighbors by summation, then transforms both the current node and the aggregated vector with the same weight matrix $\boldsymbol{\Omega}_k$ [1]:

$$\mathrm{agg}[n,k] = \sum_{m\in \mathrm{ne}[n]} \mathbf{h}_k^{(m)}, \qquad \mathbf{h}_{k+1}^{(n)} = a\!\left[\boldsymbol{\beta}_k + \boldsymbol{\Omega}_k \mathbf{h}_k^{(n)} + \boldsymbol{\Omega}_k\,\mathrm{agg}[n,k]\right].$$

In matrix form, the $n$-th column of $\mathbf{H}_k\mathbf{A}$ is the neighbor sum, yielding

$$\mathbf{H}_{k+1} = a\!\left[\boldsymbol{\beta}_k\mathbf{1}^\top + \boldsymbol{\Omega}_k\mathbf{H}_k(\mathbf{A}+\mathbf{I})\right].$$

- $\mathrm{ne}[n]$: neighbor set of node $n$.
- $\mathbf{1}$: $N\times 1$ vector of ones; the bias broadcasts to every node column.
- $\mathbf{A}+\mathbf{I}$: adjacency with self-loops so the current node is aggregated alongside neighbors.
- $a[\cdot]$: elementwise nonlinear activation such as ReLU.
- Weight sharing across nodes handles arbitrary degree and node order.

**Degree-based and Kipf normalization.** Mean aggregation averages over neighbors using the degree matrix $\mathbf{D}=\mathrm{diag}(|\mathrm{ne}[n]|)$: $\mathbf{H}_{k+1} = a[\boldsymbol{\beta}_k\mathbf{1}^\top + \boldsymbol{\Omega}_k\mathbf{H}_k(\mathbf{A}\mathbf{D}^{-1}+\mathbf{I})]$ [1]. Kipf normalization symmetrically normalizes edge contributions by both endpoint degrees, down-weighting high-degree hubs [1][2]:

$$\mathbf{H}_{k+1} = a\!\left[\boldsymbol{\beta}_k\mathbf{1}^\top + \boldsymbol{\Omega}_k\mathbf{H}_k\!\left(\mathbf{D}^{-1/2}\mathbf{A}\mathbf{D}^{-1/2}+\mathbf{I}\right)\right].$$

This is the practical form popularized by Kipf and Welling's semi-supervised graph convolution [2].

### 2.1 Combining, aggregating, and attending

Diagonal enhancement multiplies the self contribution by a learned scalar $(1+\epsilon_k)$ via $\mathbf{A}+(1+\epsilon_k)\mathbf{I}$; a separate current-node transform $\boldsymbol{\Psi}_k$ yields $\boldsymbol{\beta}_k\mathbf{1}^\top + \boldsymbol{\Omega}_k\mathbf{H}_k\mathbf{A}+\boldsymbol{\Psi}_k\mathbf{H}_k$; residual connections add or concatenate the previous embedding; max-pooling aggregation takes an elementwise maximum over neighbors [1].

**Graph attention networks (GAT)** compute edge weights from node content rather than topology alone [1][3]. After transforming embeddings $\mathbf{H}'_k = \boldsymbol{\beta}_k\mathbf{1}^\top + \boldsymbol{\Omega}_k\mathbf{H}_k$, a similarity score for neighbor $m$ and target $n$ is

$$s_{mn} = a\!\left[\boldsymbol{\phi}_k^\top \begin{bmatrix}\mathbf{h}'^{(m)}_k \\ \mathbf{h}'^{(n)}_k\end{bmatrix}\right], \qquad \mathbf{H}_{k+1} = a\!\left[\mathbf{H}'_k\,\mathrm{Softmask}[\mathbf{S},\mathbf{A}+\mathbf{I}]\right],$$

where $\mathrm{Softmask}$ applies softmax per column of $\mathbf{S}$ after setting non-neighbor entries to $-\infty$ [1]. Unlike dot-product transformer attention, keys, queries, and values here derive from the same transformed embedding, the score is a learned parametric function of concatenated pairs, and attention is masked to the graph neighborhood [1][3].

```mermaid
flowchart LR
    subgraph GCN["GCN layer: topology-weighted"]
        N1["Node n and neighbors"] --> Sum["Sum / mean / Kipf-normalized aggregation"]
        Sum --> Mix1["Linear transform + bias + activation"]
    end
    subgraph GAT["GAT layer: content-weighted"]
        N2["Node n and neighbors"] --> Pair["Pairwise similarity scores on transformed embeddings"]
        Pair --> Mask["Mask non-neighbors, softmax over neighbors"]
        Mask --> Mix2["Weighted combination of transformed embeddings + activation"]
    end
    subgraph MP["General message passing"]
        M["For each edge m -> n: compute message m_mn(h_m, h_n, e_mn)"] --> AGG["Order-invariant aggregate: sum/mean/max/attention"]
        AGG --> UPD["Update h_n with aggregate and h_n"]
    end
```

*Figure 2: GCN, GAT, and general message passing. GCN weights neighbors by topology; GAT weights neighbors by learned content-dependent scores; both are instances of order-invariant aggregation followed by an update.*

> [!question]- Think first: Why does summation aggregation make node embeddings grow with degree, and how do mean and Kipf normalization change the behavior?
> **Solution:** Summing $d$ random neighbor vectors gives variance/magnitude proportional to $d$, so high-degree nodes receive larger signals. Mean aggregation divides by $d$ (via $\mathbf{A}\mathbf{D}^{-1}$), making the scale degree-independent at the cost of diluting information from very high-degree hubs. Kipf normalization divides by $\sqrt{d_n d_m}$, partially preserving the hub's importance while preventing degree-driven explosion; it downweights contributions from high-degree neighbors.

## 3. Inductive versus transductive learning and batching

Most deep learning is **inductive**: fit parameters on labeled training data, then apply the learned rule to new inputs. A **transductive** model sees labeled and unlabeled data together and outputs labels for the unlabeled nodes without necessarily learning a reusable rule; it can exploit unlabeled structure but must retrain when new data arrive [1]. Graph-level tasks require an inductive setting (multiple labeled graphs). Node and edge tasks occur in both settings; a social or citation network with one huge graph is typically transductive [1].

To train on a large graph, each node's receptive field is its $k$-hop neighborhood (analogous to a CNN receptive field) [1]. Batching labeled nodes therefore requires their union of neighborhoods, which can expand to the whole graph in dense or deep settings (the graph expansion / neighbor explosion problem). Two remedies are **neighborhood sampling** (sample a fixed number of neighbors per layer when building each batch, adding dropout-like regularization) and **graph partitioning** (cluster the graph into low-edge-cut subgraphs and use them as batches, optionally reinstating cross-subgraph edges) [1]. Batch graph classification by treating multiple graphs as disjoint components of one large adjacency matrix and pooling separately per graph [1].

> [!warning] Production / technical rigor note
> The textbook's formulation is clean but omits two standard production concerns in graph deep learning. First, **over-smoothing**: repeated aggregation of neighbors drives node representations toward a shared constant as depth grows, so most practical GCNs use 2–4 layers; residual connections, jumping knowledge, pair normalization, or decoupled propagation (e.g., pre-computing normalized adjacency powers) mitigate this. Second, message passing cannot distinguish certain non-isomorphic regular graphs (expressive power is bounded by the 1-WL color refinement test), so tasks requiring counting triangles or distinguishing symmetric structures need higher-order or positional features.

## 4. Edge embeddings and edge graphs

To update edge embeddings, convert the graph to its **edge graph** (line graph/adjoint graph): each original edge becomes a node, and two new nodes connect when their original edges share an endpoint [1]. This allows exactly the same GNN machinery to process edge features; when both node and edge embeddings exist, four update types (node-to-node, node-to-edge, edge-to-node, edge-to-edge) can be alternated [1].

```python
import torch
import torch.nn as nn

class GCNLayer(nn.Module):
    """Kipf-normalized GCN layer: H' = act(bias + Omega H (D^-1/2 A D^-1/2 + I))."""
    def __init__(self, d_in: int, d_out: int):
        super().__init__()
        self.linear = nn.Linear(d_in, d_out)  # Omega and beta (bias shared across nodes)

    def forward(self, H: torch.Tensor, A: torch.Tensor) -> torch.Tensor:
        # H: (N, d_in), A: (N, N) symmetric binary adjacency (no self-loops)
        N = A.size(0)
        A_hat = A + torch.eye(N, device=A.device)
        deg = A_hat.sum(dim=1).clamp(min=1)
        D_inv_sqrt = torch.diag(deg.pow(-0.5))
        A_norm = D_inv_sqrt @ A_hat @ D_inv_sqrt
        return torch.relu(self.linear(A_norm @ H))  # (N, d_out)

# Mini example: 4-node path graph
A = torch.tensor([
    [0., 1., 0., 0.],
    [1., 0., 1., 0.],
    [0., 1., 0., 1.],
    [0., 0., 1., 0.],
])
X = torch.randn(4, 8)
gcn = GCNLayer(8, 16)
print(gcn(X, A).shape)  # (4, 16)
```

## Key takeaways

- Graph data combine an adjacency matrix with node and edge embeddings; adjacency powers encode walks and multi-hop connectivity, and node indices are arbitrary.
- GNN layers must be permutation-equivariant; graph-level heads restore invariance by permutation-invariant pooling such as mean, sum, or max.
- A basic spatial GCN aggregates neighbor embeddings, transforms current and neighbor sums with shared weights, adds bias, and applies a nonlinearity; $\mathbf{A}+\mathbf{I}$ includes self-loops.
- Mean aggregation removes degree-scale bias, Kipf normalization symmetrically down-weights high-degree hubs, max pooling captures robust local features, and attention learns content-dependent neighbor weights.
- Inductive learning learns a reusable rule from multiple graphs; transductive learning fits a single partially labeled graph, requiring neighborhood sampling or graph partitioning to batch large graphs.
- Depth is constrained by neighbor expansion and over-smoothing, and standard message passing has expressiveness limits on certain graph structures.
- Edge graphs convert edge-update problems into the same node-update machinery.

## Chapter exam

Pass bar: answer every question below from first principles; this exam aligns with the §5 solo pass standard in [[AI/01_Courses/Understanding_Deep_Learning/00_Study_Plan|00_Study_Plan]].

### Question 1

A GCN layer has input dimension $D=8$, output dimension $D'=16$, and $N=100$ nodes. How many trainable parameters does the layer have (with bias) in the simple formulation $\mathbf{H}' = a[\boldsymbol{\beta}\mathbf{1}^\top + \boldsymbol{\Omega}\mathbf{H}(\mathbf{A}+\mathbf{I})]$? How does this compare to a per-node fully connected layer with $N$ separate weight matrices?

> [!success]- Show solution
> **Answer:** $\boldsymbol{\Omega}\in\mathbb{R}^{16\times 8}$ has 128 weights and $\boldsymbol{\beta}\in\mathbb{R}^{16}$ has 16 biases, total 144 parameters. A per-node scheme with a separate $16\times 8$ matrix per node would use $100\cdot 16\cdot 8 = 12{,}800$ weights plus biases (12,800–16,100 depending on bias sharing), roughly 100× more. The GCN shares parameters across all nodes.
>
> **Why:** Parameter sharing is the graph analogue of convolutional weight sharing; it handles arbitrary graph sizes and enforces consistent processing of every node.

### Question 2

Show that the GCN update $\mathbf{H}' = a[\boldsymbol{\beta}\mathbf{1}^\top + \boldsymbol{\Omega}\mathbf{H}(\mathbf{A}+\mathbf{I})]$ is permutation-equivariant, and show that $\mathbf{y}=\mathrm{sig}(\beta_K+\boldsymbol{\omega}_K\mathbf{H}_K\mathbf{1}/N)$ is permutation-invariant.

> [!success]- Show solution
> **Answer:** Under node permutation $\mathbf{P}$, $\mathbf{H}\to\mathbf{H}\mathbf{P}$ and $\mathbf{A}\to\mathbf{P}^\top\mathbf{A}\mathbf{P}$. Then $\mathbf{H}\mathbf{P}(\mathbf{P}^\top\mathbf{A}\mathbf{P}+\mathbf{I}) = \mathbf{H}(\mathbf{A}+\mathbf{I})\mathbf{P}$, since $\mathbf{P}\mathbf{P}^\top=\mathbf{I}$; multiplying on the left by $\boldsymbol{\Omega}$ and adding broadcast bias preserves the column permutation, and elementwise $a$ commutes with permutation, so $\mathbf{H}'\to\mathbf{H}'\mathbf{P}$. For the graph head, $\mathbf{H}_K\mathbf{P}\mathbf{1} = \mathbf{H}_K\mathbf{1}$ because $\mathbf{P}\mathbf{1}=\mathbf{1}$, so the scalar output is unchanged.
>
> **Why:** Equivariance arises from multiplying adjacency on the right consistently with the node axis; invariance arises because uniform pooling ignores column order.

### Question 3

Explain why a very deep GCN (say 50 layers) often performs worse than a 2–3 layer GCN on a citation network, despite having more capacity.

> [!success]- Show solution
> **Answer:** Each layer expands the receptive field one hop, so 50 layers mix information from extremely distant parts of the graph and cause over-smoothing: repeated averaging drives node representations toward a common stationary vector, erasing local distinctions. Additionally, deep graph networks suffer optimization difficulties and neighbor explosion during batching. Two to three layers preserve useful local structure while integrating modest context.
>
> **Why:** Over-smoothing is the graph analogue of repeatedly blurring an image; the aggregation operator's low-pass nature washes out signal with depth.

### Question 4

Derive the matrix form of mean neighbor aggregation and contrast it with Kipf normalization for two nodes: node $u$ of degree 2 connected to hub $v$ of degree 100, and node $u$ of degree 2 connected to leaf $w$ of degree 2.

> [!success]- Show solution
> **Answer:** Mean aggregation uses $\mathbf{A}\mathbf{D}^{-1}$, weighting every neighbor of $n$ by $1/d_n$ regardless of the neighbor's degree. Thus hub $v$ contributes weight $1/2$ to $u$ under mean aggregation, same as leaf $w$. Kipf normalization uses edge weight $1/\sqrt{d_n d_m}$: for $v$ the weight is $1/\sqrt{2\cdot100}\approx 0.071$, and for $w$ it is $1/\sqrt{2\cdot2}=0.5$. Kipf thus down-weights the hub's message, preventing a high-degree node from dominating its neighbors' representations.
>
> **Why:** Symmetric degree normalization keeps the propagation operator bounded in spectrum and tempers hub influence, which matters on scale-free graphs.

### Question 5

Compare GAT attention with transformer self-attention. Name three concrete differences from the textbook formulation.

> [!success]- Show solution
> **Answer:** (1) In the textbook GAT, keys, queries, and values are all the same linearly transformed node embeddings, whereas transformers compute separate Q, K, V projections. (2) GAT's similarity score is a learned activation of a parameter vector applied to concatenated node pairs (or an additive/dot-product variant), not the scaled dot product of separate queries and keys. (3) Attention is masked by $\mathbf{A}+\mathbf{I}$ so each node attends only to itself and graph neighbors, whereas full self-attention lets every token attend to every other token. Multi-head GAT exists but combines heads symmetrically.
>
> **Why:** GNN attention is designed for irregular topology and edge-masked neighborhoods; transformer attention is designed for dense sequence interactions with separate learned projections.

### Question 6

You have a single citation graph with 2 million nodes and labels for 1% of nodes. Explain the transductive setup and describe a batching plan that keeps memory bounded.

> [!success]- Show solution
> **Answer:** Train and evaluate on the same graph: minimize cross-entropy only on the labeled nodes, then predict labels for the remaining nodes using their $k$-hop neighborhoods. Because the full $k$-hop expansion of batches is huge, use neighborhood sampling: sample a fixed fan-out (e.g., 10 neighbors per hop) for each seed labeled node at every layer, constructing a small computation subgraph per batch. Alternatively, partition the graph into low-edge-cut clusters and use subgraphs (or unions with reinstated edges) as batches. At inference, compute predictions from each node's $k$-hop neighborhood without storing all intermediate full-graph activations.
>
> **Why:** A single monolithic graph prevents standard independent-sample batching; sampling or partitioning bounds per-batch computation and acts as a regularizer while preserving the transductive label objective.

### Question 7

Why is a graph-level pooling head such as mean pooling preferred over simply taking the embedding of one chosen "representative" node?

> [!success]- Show solution
> **Answer:** A representative node's embedding depends on which node's index was chosen and on local topology around that node; permutation of node indices changes the choice, breaking invariance and discarding information from the rest of the graph. Mean (or sum/max) pooling aggregates all node embeddings in a permutation-invariant way, ensuring the graph representation reflects the whole graph consistently.
>
> **Why:** Graph identity is independent of node ordering; only order-invariant reductions can feed a graph-level classifier without leaking arbitrary indexing.

### Question 8

A team builds a GNN for molecular toxicity prediction with 5,000 labeled molecules of varying size. Is this inductive or transductive, and how should they batch variable-size graphs efficiently?

> [!success]- Show solution
> **Answer:** It is inductive: learn a mapping from molecule graph to toxicity label and apply it to new unseen molecules (graph-level task). Batch variable-size graphs by treating the graphs in a batch as disjoint components of one large block-diagonal adjacency matrix, then apply the GNN once and perform separate graph-level mean pooling per graph using component membership masks before the loss.
>
> **Why:** Block-diagonal batching matches the mathematical independence of graphs while keeping one vectorized forward pass; separate pooling ensures each graph's representation includes only its own nodes.

## References

[1] Simon J. D. Prince (2023/2026). *Understanding Deep Learning.* MIT Press. ISBN 978-0-262-04864-4. Chapter 13 — graph representation, permutation symmetry, GCN layers, inductive/transductive learning, graph attention, edge graphs.

[2] Thomas N. Kipf and Max Welling (2016). *Semi-Supervised Classification with Graph Convolutional Networks.* arXiv:1609.02907. https://arxiv.org/abs/1609.02907 — introduces the graph convolutional network and normalized adjacency propagation for semi-supervised node classification.

[3] Petar Veličković, Guillem Cucurull, Arantxa Casanova, Adriana Romero, Pietro Liò, and Yoshua Bengio (2017). *Graph Attention Networks.* arXiv:1710.10903. https://arxiv.org/abs/1710.10903 — introduces content-dependent masked attention over graph neighborhoods with multi-head aggregation.

**Next chapter:** [[AI/01_Courses/Understanding_Deep_Learning/03_Generative_Models_RL_And_Theory/01_Generative_Models_GANs_And_Normalizing_Flows|01 — Generative models, GANs, and normalizing flows]]
