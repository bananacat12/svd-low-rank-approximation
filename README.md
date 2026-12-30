# SVD & Low-Rank Approximation

From the theoretical foundations of Singular Value Decomposition (SVD) to optimal low-rank approximation via the Eckart–Young–Mirsky theorem, with hands-on numerical experiments and image compression demos.

## Overview

The notebook walks through:

1. **Hand-Computed SVD** — Constructing SVD on a 2×2 matrix using `eigh` (without calling `np.linalg.svd`).
2. **Grayscale Image to Matrix** — Representing images as numerical matrices and analyzing their singular value spectrum.
3. **Interpreting U and V** — Understanding left and right singular vectors geometrically.
4. **Truncated SVD & Choosing Rank `k`** — Reconstructing `A_k = U[:, :k] · diag(s[:k]) · Vt[:k, :]`.
5. **Eckart–Young–Mirsky Optimality** — Verifying empirically that `A_k` achieves the optimal low-rank approximation.
6. **Animated Rank-k Reconstruction** — Visualizing progressive detail recovery as `k` grows.
7. **Color Image Compression** — Applying SVD across RGB channels.
8. **Numerical Accuracy & Norms** — Checking orthonormality to machine precision and comparing Frobenius vs. spectral error norms.
9. **Computational Cost & Compression Ratio** — Comparing full SVD vs. truncated SVD complexity.
10. **Denoising & Modern AI Context** — Filtering high-frequency tail components and connecting low-rank factorization to modern machine learning (e.g., LoRA).

## Repository Structure

```text
.
├── code.ipynb      # Interactive SVD & low-rank approximation notebook
├── .gitignore
└── README.md
```

## Usage

Open and run `code.ipynb` in Jupyter Notebook or VS Code with Python 3 and standard scientific libraries (`numpy`, `matplotlib`, `Pillow`).
