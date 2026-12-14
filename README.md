# Hyperbolic Restricted Boltzmann Machine

**Implementation of standard Bernoulli and prototype Hyperbolic Restricted Boltzmann Machines for learning and reconstructing hierarchical WordNet data.**

Master's capstone project, MS in Computational and Data Sciences, Chapman University.

---

## Motivation
 
Standard Restricted Boltzmann Machines (RBMs) use Euclidean arithmetic, which is not well suited to hierarchical, tree-like data. This project explores whether replacing standard real-valued weights and biases with hyperbolic numbers can help an RBM learn hierarchical structure, using the WordNet noun hierarchy as a test case.
 
---

## Features

- **Data Extraction**  
  - Use NLTK to pull synset hierarchies from WordNet (e.g. `animal.n.01`, `dog.n.01`, `pug.n.01`).
  - Convert hypernym/hyponym trees into binary feature matrices.

- **Models**  
  - **Bernoulli RBM**  
    - Built with scikit-learn’s `BernoulliRBM`.  
  - **Hyperbolic RBM**  
    - Prototype implementation using hyperbolic (split-complex) numbers (`j² = +1`) for weights & biases.  
    - Custom hyperbolic arithmetic, activation, sampling, and contrastive divergence.

- **Evaluation & Visualization**  
  - Reconstruction error (direct & extended layers).  
  - Weight heatmaps, activation histograms.  
  - Tree-structured graph visualizations with NetworkX + Graphviz.  
  - Two-layer neighborhood highlighting around test nodes (e.g. `pug.n.01`).

---
 
## Experiment
 
Both models were trained on the WordNet `mammal` subtree (about 1,170 synsets), each with 50 hidden units:
 
| Model | Hidden Units | Epochs |
|---|---|---|
| Bernoulli RBM | 50 | 50 |
| Hyperbolic RBM (prototype) | 50 | 3 |
 
The hyperbolic model was trained for far fewer epochs because its custom arithmetic is much slower than standard floating-point operations, so the comparison between models is preliminary.
 
---

## Limitations & Future Work
 
- **Training time:** Hyperbolic arithmetic is more computationally intensive than standard operations. Rewriting the model in PyTorch would enable GPU acceleration and longer training.
- **Geometry:** Future versions could implement a full hyperbolic-geometry model (e.g., Poincaré ball with Riemannian optimization), or treat curvature as a learnable parameter.
- **Evaluation:** A larger evaluation across the full WordNet hierarchy or other hierarchical datasets (e.g., biomedical ontologies) would provide stronger evidence of effectiveness.
 
---

## Repository Contents
 
- `RBM_v2.ipynb` – data extraction, both models, evaluation, and visualizations
- [`Hyperbolic_Restricted_Boltzmann_Machine.pdf`](Hyperbolic_Restricted_Boltzmann_Machine.pdf) – [written report]
- [`Hyperbolic_RBM_Slides.pdf`](Hyperbolic_RBM_Slides.pdf) – [slides]
 
**Tools:** Python, NumPy, scikit-learn, NLTK, Matplotlib, NetworkX, Graphviz
