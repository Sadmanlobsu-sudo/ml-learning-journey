# Learning Journal

Use this file to log short session notes, what you implemented, array/tensor shapes you figured out, and exact questions you still have.

### Session Progress Checklist
- [ ] I can explain the current topic in my own words.
- [ ] I can write a small working implementation without copying line by line.
- [ ] I can explain the important array/tensor shapes.
- [ ] I have saved the work in a notebook or Python script and committed it.
- [ ] I know what I do not understand yet, and have written down the exact question.

---

## Phase 00 — Environment Setup
**Status:** COMPLETED 🎉

- [x] Python installed and verified
- [x] Git repository initialized
- [x] GitHub repository created and connected
- [x] Virtual environment created
- [x] ML libraries installed
- [x] Jupyter Notebook configured
- [x] Python kernel verified
- [x] First notebook executed
- [x] Initial practice committed and pushed

---

## Phase 01 — Foundations
**Status:** IN PROGRESS ⏳

- [x] Targeted Python revision (freeCodeCamp) — [`Python_fundamentals_1.ipynb`](./01-foundations/Python_fundamentals_1.ipynb)
- [x] NumPy beginner tutorial (Keith Galli / freeCodeCamp) — [`Numpy_fundamentals_1.ipynb`](./01-foundations/Numpy_fundamentals_1.ipynb)
- [x] *Python Data Science Handbook* (Jake VanderPlas) — Chapter 2: NumPy (`NumPy_fundamentals_2` & `3`) — [`Numpy_fundamentals_2.ipynb`](./01-foundations/Numpy_fundamentals_2.ipynb), [`Numpy_fundamentals_3.ipynb`](./01-foundations/Numpy_fundamentals_3.ipynb)
- [x] Handpicked `numpy-100` practice (`rougier/numpy-100`, 15 core exercises) — [`Numpy_fundamentals_4.ipynb`](./01-foundations/Numpy_fundamentals_4.ipynb)
- [x] `numpy-tutorials` SVD image compression (2D grayscale + batched 3D RGB) — [`Numpy_fundamentals_5.ipynb`](./01-foundations/Numpy_fundamentals_5.ipynb)
- [ ] *Python Data Science Handbook* (Jake VanderPlas) — Pandas & Matplotlib sections + practice notes
- [ ] Matplotlib beginner handout — figures/axes, subplots, sigmoid & loss plots
- [ ] Math lane — 3Blue1Brown *Essence of Linear Algebra* & *Essence of Calculus* (key topics + NumPy examples)
- [ ] **Phase 1 Exit Project (Notebook A):** Explore and clean a real tabular dataset with Pandas
- [ ] **Phase 1 Exit Project (Notebook B):** Use NumPy + Matplotlib to plot functions, compare vectors/matrices, and visualize a simple dataset

---

## Future Planning (Post-NumPy Roadmap)

Now that core NumPy mechanics (shapes, slicing, views vs. copies, broadcasting, masking, ufuncs, `out=` buffers, and matrix multiplication) are solid, stop grinding the remaining `numpy-100` puzzles and transition directly toward ML:

1. **Finish Phase 1 Data & Visualization (Next Immediate Step):**
   - Work through *Python Data Science Handbook* Chapters 3 (Pandas) & 4 (Matplotlib) alongside the Matplotlib beginner handout.
   - Pair with 3Blue1Brown (*Essence of Linear Algebra* & *Essence of Calculus*) by coding small visual NumPy/Matplotlib demos.
2. **Ship Phase 1 Exit Projects:**
   - **Notebook A:** Clean and explore a real tabular dataset end-to-end in Pandas.
   - **Notebook B:** Plot ML-relevant functions (sigmoid, ReLU, loss curves), vector/matrix transforms, and dataset distributions with NumPy + Matplotlib.
3. **Move to Phase 2 — Classical ML (`02-classical-ml/`):**
   - Train/validation/test splits, linear & logistic regression, regularization, decision trees, ensembles, and proper evaluation baselines with `scikit-learn`.
4. **Bridge into Phase 3 — Neural Networks from Scratch (`03-neural-networks-from-scratch/`):**
   - Revisit `numpy-tutorials` (`tutorial-deep-learning-on-mnist.md`) to build a pure-NumPy MNIST classifier, then expand into modular layers, activations, losses, and backprop before moving to PyTorch (Phase 4).

---

## Log

### 2026-12-30 — Phase 1: NumPy Part 5 (SVD Image Compression — 2D Grayscale & Batched 3D RGB)
- **What I did:** Inspired by [NumPy Tutorials (`tutorial-svd.md`)](https://numpy.org/numpy-tutorials/content/tutorial-svd.html), built `01-foundations/Numpy_fundamentals_5.ipynb` using a custom image (`data/mitsuri_kanroji.jpg`), Rec. 709 luminance conversion, singular-value spectrum plotting, cumulative energy ($s^2$) rank selection (`95%`, `99%`, `99.9%` via `np.searchsorted`), 2D grayscale reconstruction, and batched 3D RGB SVD reconstruction (`np.transpose`, `keepdims=True`, `None` broadcasting, and batched `@`).
- **Next step:** Move on to Pandas & Matplotlib (*Python Data Science Handbook* Chapters 3–4) and the Phase 1 exit notebooks.

### 2026-12-29 — Phase 1: Handpicked `numpy-100` Practice & Pivot Toward ML
- **What I did:** Created and documented `01-foundations/Numpy_fundamentals_4.ipynb` with 15 handpicked exercises from Nicolas P. Rougier's [`rougier/numpy-100`](https://github.com/rougier/numpy-100) repository—covering strided slicing & `np.tile`, fancy border indexing, `np.diag`, `np.unravel_index`, structured RGBA `dtype`s, $Z$-score normalization, `@` matrix multiplication, rounding/truncation semantics, `np.datetime64`, in-place `out=` memory buffers, `np.fromiter`, `np.add.reduce`, `np.allclose` vs `np.array_equal`, and `flags.writeable = False`.
- **Decision:** Stopping `numpy-100` at these 15 core problems instead of completing all 100, as the 80/20 NumPy skills needed for ML are covered.
- **Next step:** Move on to Pandas & Matplotlib (*Python Data Science Handbook* Chapters 3–4) and the Phase 1 exit notebooks.

### 2026-12-27 to 2026-12-28 — Phase 1: NumPy Part 3 (Ufuncs, Fancy Indexing & Vectorized $k$-NN)
- **What I did:** Completed `01-foundations/Numpy_fundamentals_3.ipynb` from *Python Data Science Handbook* Ch. 2 using `Seattle2014.csv` (`.reduce`, `.accumulate`, `.outer`, NaN-safe aggregations, boolean masks & bitwise operators, fancy indexing, and vectorized $k$-Nearest Neighbors via `np.argpartition`), plus broadcasting notes with video credits.

### 2026-12-25 — Phase 1: NumPy Part 2 (Views, Broadcasting & Boolean Masks)
- **What I did:** Completed `01-foundations/Numpy_fundamentals_2.ipynb` from *Python Data Science Handbook* Ch. 2 using `president_heights.csv` and `Seattle2014.csv` (PRNG seeding, array views vs. `.copy()`, reshaping & `np.newaxis`, concatenation/splitting, `%timeit` ufunc benchmarks, aggregations, 1D/2D broadcasting, mean-centering, and boolean masking).

### 2026-12-24 (Late Evening) — Phase 1: Targeted Python Revision
- **What I did:** Completed and polished `01-foundations/Python_fundamentals_1.ipynb` (freeCodeCamp Python Programming Fundamentals: types, list slicing, f-strings, booleans, conditionals, functions & scope).

### 2026-12-24 (Evening) — Phase 1: NumPy Fundamentals Complete
- **What I did:** Completed Keith Galli's NumPy beginner tutorial and pushed `01-foundations/Numpy_fundamentals_1.ipynb` (array attributes, 2D/3D slicing, initialization, submatrix replacement, elementwise math, `np.matmul`).
- **Next step:** Work through relevant NumPy, Pandas, and Matplotlib chapters in *Python Data Science Handbook* (Jake VanderPlas) alongside the Matplotlib beginner handout and 3Blue1Brown math lane.

### 2026-12-24 — Phase 0: Repository & Environment Setup
- **What I did:** Initialized `ml-learning-journey` with a phase-by-phase folder structure aligned with the Sequential Learning Guide, set up `.venv`, installed core ML libraries, verified the Jupyter kernel, and ran & pushed the starter notebook.
- **Starting point:** Basic Python exposure, first 4 videos of 3Blue1Brown Neural Networks series, and ~60 pages of *Neural Networks from Scratch in Python*.
- **Next step:** Begin Phase 1 (Python targeted revision, NumPy, Matplotlib, Pandas, and 3Blue1Brown Linear Algebra/Calculus).
