# ML Learning Journey

My personal learning journal and code repository documenting my progression from Python & Data Science foundations to Classical Machine Learning, Neural Networks from Scratch, PyTorch, Deep Learning, and Transformers/LLMs.

> **Philosophy:** Learn by implementing, experimenting, debugging, and documenting concepts—not passively watching tutorials.  
> **Guiding Principle:** Follow one phase at a time in order. Roughly 30% reading/watching and 70% coding.

---

## Learning Roadmap

| Phase | Folder | Focus | Main Output / Exit Check | Status |
| :--- | :--- | :--- | :--- | :--- |
| **0 · Setup** | [`00-setup/`](./00-setup/) | Python environment, Jupyter, Git/GitHub | Run & save a notebook, install packages, push repo | ✅ Done |
| **1 · Foundations** | [`01-foundations/`](./01-foundations/) | Python, NumPy, Pandas, Matplotlib, Math refresh | Two clean EDA/plotting notebooks; comfortable with array shapes | ⏳ In Progress |
| **2 · Classical ML** | [`02-classical-ml/`](./02-classical-ml/) | Regression, classification, validation, trees, ensembles | One tabular ML project with proper baseline & evaluation | ⬜ Pending |
| **3 · Neural Nets from Scratch** | [`03-neural-networks-from-scratch/`](./03-neural-networks-from-scratch/) | Forward pass, activations, loss, backprop, optimizers | Working NumPy neural network on a small classification task | ⬜ Pending |
| **4 · PyTorch** | [`04-pytorch/`](./04-pytorch/) | Tensors, autograd, `nn.Module`, DataLoaders, train/eval loops | Rebuild a Phase 3 task in PyTorch + MNIST/Fashion-MNIST | ⬜ Pending |
| **5 · Deep Learning Breadth** | [`05-deep-learning-breadth/`](./05-deep-learning-breadth/) | CNNs, transfer learning, sequence models | Documented vision or text project with error analysis | ⬜ Pending |
| **6 · Transformers & LLMs** | [`06-transformers-and-llms/`](./06-transformers-and-llms/) | Micrograd, makemore, attention, mini-GPT | Small character-level LM / mini-transformer | ⬜ Pending |
| **7 · Optional Research** | [`07-rl-and-imitation-learning/`](./07-rl-and-imitation-learning/) | RL, behavior cloning, imitation learning | Controlled agent experiment with baselines & ablations | ⬜ Pending |

---

## Anti-Overwhelm Rules

At any given time, keep only these active:
1. **One primary resource** for the current phase.
2. **One explainer** when a concept doesn't click (e.g., 3Blue1Brown or StatQuest).
3. **One reference** for syntax/details (official docs or handbook).
4. **One project** that uses what you are learning.

---

## How to Run Locally

1. Create and activate a virtual environment inside `ml-learning-journey/`:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. Install core packages as you need them:
   ```powershell
   pip install numpy pandas matplotlib scikit-learn jupyter
   ```
3. Open the folder in VS Code (with the Python & Jupyter extensions) or launch Jupyter:
   ```powershell
   jupyter notebook
   ```

---

## Learning Journal

Daily/session reflections, questions, and milestones are logged in [`JOURNAL.md`](./JOURNAL.md).
