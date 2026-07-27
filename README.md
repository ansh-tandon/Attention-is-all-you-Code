# 🧠 Attention Mechanisms From Scratch

Welcome to **Attention Mechanisms From Scratch**! This repository is designed to help you deeply understand the core components of modern Large Language Models (LLMs) by building them from the ground up.

Instead of relying on high-level abstractions from PyTorch or TensorFlow, we implement these mechanisms purely in **NumPy**. This forces us to understand the underlying matrix multiplications, dimension shaping, and mathematics—giving us a much stronger foundation before moving to optimized deep learning frameworks.

## 🚀 What's Included (Roadmap)

We cover the progression of attention mechanisms, starting from the basics and moving towards advanced, state-of-the-art inference optimizations used in production.

- [x] **Self-Attention Mechanism**: The fundamental building block. Understanding Queries, Keys, Values, Scaled Dot-Product, and the Softmax operation.
- [ ] **Multi-Head Attention**: Extending self-attention to multiple representation subspaces, as described in the original "Attention Is All You Need" paper.
- [ ] **Paged Attention & KV Cache (vLLM)**: Understanding how modern inference engines like vLLM optimize memory during text generation by paging the Key-Value cache.

## 📂 Repository Contents

- **[`Self_Attention_From_Scratch_NumPy.ipynb`](./Self_Attention_From_Scratch_NumPy.ipynb)**: A highly-commented, step-by-step Jupyter Notebook implementing scaled dot-product self-attention from scratch using pure NumPy.
- *(Additional notebooks for Multi-Head and Paged Attention coming soon...)*

## 🛠️ Getting Started

To run the notebooks locally and experiment with the matrices yourself, follow these steps:

### Prerequisites
1. Ensure you have Jupyter Notebook or JupyterLab installed (or use an IDE that supports notebooks like VS Code).
2. Python 3.8+ is recommended.

### Installation
Clone the repository and install the required dependencies. We use `numpy` for the core from-scratch implementations, and `torch` (PyTorch) for subsequent comparisons.

```bash
# Clone the repository (replace with your actual repo link once uploaded)
git clone https://github.com/yourusername/attention-mechanisms-from-scratch.git
cd attention-mechanisms-from-scratch

# Install dependencies
pip install numpy torch jupyterlab
```

### Usage
Launch Jupyter and open the notebooks to follow along!
```bash
jupyter notebook
```
Alternatively, simply open the `.ipynb` files directly in your IDE (like VS Code).

## 💡 Why NumPy?
Using PyTorch's `nn.MultiheadAttention` is incredibly easy, but it hides the magic. By writing the raw matrix operations (like `Q @ K.T`) and manually managing the scaling and dimensions ourselves, the transition to understanding advanced topics like FlashAttention or PagedAttention becomes significantly more intuitive.
