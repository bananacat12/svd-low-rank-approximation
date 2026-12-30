# SVD & Low-Rank Approximation

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Linear%20Algebra-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/Status-Complete-2EA44F)

From the mathematical foundations of **Singular Value Decomposition (SVD)** to **optimal low-rank approximation** via the **Eckart–Young–Mirsky theorem** — combining hand-derived linear algebra, machine-precision numerical verification, image compression, denoising, and connections to modern AI (LoRA).

---

## Highlights

- **From-Scratch 2×2 SVD:** Implemented using only `eigh` (without `np.linalg.svd`), matching NumPy to machine precision (`U` error `1.33e-15`, `σ` error `9.44e-16`, `Vᵀ` error `2.22e-16`).
- **Orthonormality Verified:** On a `678 × 452` image matrix, `‖UᵀU − I‖_max = 2.55e-15` and `‖VᵀV − I‖_max = 2.78e-15`.
- **Eckart–Young–Mirsky Optimality:** Empirically confirmed that Truncated SVD (`A_k`) matches Alternating Least Squares (ALS) at rank `k = 20` with error `24.603960` (`gap = 0.000e+00`).
- **Both Error Norms Validated:** Verified numerically across ranks `k = 1` to `200`:
  - Frobenius norm: `‖A − A_k‖_F = √(∑_{i > k} σ_i²)`
  - Spectral norm: `‖A − A_k‖_2 = σ_{k+1}`
- **Modern AI Connection (LoRA):** A `4096 × 4096` dense weight matrix (`16,777,216` parameters) replaced by a rank-8 LoRA update (`65,536` parameters) achieves a **256× parameter reduction** using the exact same compression law.

---

## Image Compression Results (`678 × 452` Grayscale)

```text
CR(k) = (m · n) / (k · (m + n + 1))
```

| Rank `k` | Retained Energy | Relative Error | Parameters | Compression Ratio |
|---:|---:|---:|---:|---:|
| **1** | 90.27% | 0.31187 | 1,131 | **271.0×** |
| **2** | 93.48% | 0.25543 | 2,262 | **135.5×** |
| **5** | 97.20% | 0.16746 | 5,655 | **54.2×** |
| **10** | 98.34% | 0.12890 | 11,310 | **27.1×** |
| **20** | 99.07% | 0.09623 | 22,620 | **13.5×** |
| **50** | 99.64% | 0.05988 | 56,550 | **5.4×** |
| **100** | 99.87% | 0.03581 | 113,100 | **2.7×** |
| **200** | 99.98% | 0.01371 | 226,200 | **1.4×** |

*Energy thresholds on the test image:* `≥ 90%` at `k = 1` · `≥ 95%` at `k = 3` · `≥ 99%` at `k = 19` · `≥ 99.9%` at `k = 114`.

---

## Frobenius vs. Spectral Error Norms

| Rank `k` | `‖A − A_k‖_F` | `√(∑_{i>k} σ_i²)` | `‖A − A_k‖_2` | `σ_{k+1}` |
|---:|---:|---:|---:|---:|
| 1 | 79.736420 | 79.736420 | 45.747620 | 45.747620 |
| 5 | 42.815004 | 42.815004 | 14.260581 | 14.260581 |
| 10 | 32.956162 | 32.956162 | 8.443896 | 8.443896 |
| 20 | 24.603960 | 24.603960 | 5.021345 | 5.021345 |
| 50 | 15.309873 | 15.309873 | 2.386798 | 2.386798 |
| 100 | 9.156288 | 9.156288 | 1.226103 | 1.226103 |
| 200 | 3.505767 | 3.505767 | 0.505738 | 0.505738 |

---

## Notebook Walkthrough

```mermaid
flowchart LR
    A["Theory & 2×2 SVD<br/>via eigh"] --> B["Singular Spectrum<br/>& U, V Geometry"]
    B --> C["Truncated SVD<br/>A_k & Choosing k"]
    C --> D["Eckart–Young–Mirsky<br/>vs. ALS Check"]
    D --> E["Grayscale, Color<br/>& Denoising Demos"]
    E --> F["Norms, Complexity<br/>& LoRA Context"]
```

| Section | Topic |
|---|---|
| **1** | Hand-computed SVD on a `2 × 2` matrix (`eigh` only) & `4 × 4` ratings intuition |
| **2–4** | Converting grayscale images to matrices, singular spectrum analysis, geometry of `U` and `V` |
| **5–7** | Truncated SVD (`A_k`), Eckart–Young–Mirsky optimality check vs. ALS, inline animated rank-`k` demo |
| **8–9** | RGB color image compression and summary tables |
| **10–12** | Numerical accuracy, orthonormality, Frobenius vs. spectral norms, computational cost (`O(min(m²n, mn²))` vs. `O(mnk + k²(m+n))`) |
| **13–14** | High-frequency tail denoising and low-rank adaptation in modern AI (LoRA) |

---

## Repository Structure

```text
svd-low-rank-approximation/
├── code.ipynb      # Complete interactive notebook (theory, experiments & demos)
├── .gitignore
└── README.md
```

---

## Getting Started

```bash
git clone https://github.com/bananacat12/svd-low-rank-approximation.git
cd svd-low-rank-approximation

pip install numpy matplotlib pillow jupyter
jupyter notebook code.ipynb
```

> **Note:** The notebook includes executed outputs inline. To re-run the image compression sections locally, provide your own `images.jpeg` (grayscale/test image) and `images-color.jpeg` (RGB image) in the working directory (or upload them when prompted in Google Colab).
