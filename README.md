# SVD & Low-Rank Approximation

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)

A hands-on linear algebra study of **Singular Value Decomposition (SVD)** and **optimal low-rank approximation** (Eckart–Young–Mirsky theorem) — combining a from-scratch `2×2` derivation, machine-precision numerical checks, grayscale/color image compression, and high-frequency tail denoising.

> **TL;DR:** On a `678 × 452` grayscale image, retaining just **`k = 20`** singular components preserves **99.07%** of signal energy at **13.5×** parameter compression (`rel.err = 0.0962`).

---

## Visual Results

### Progressive Rank-`k` Reconstruction

![Truncated SVD Reconstruction Comparison](assets/truncated_svd_comparison.png)

### Singular Spectrum & Cumulative Energy

![Singular Spectrum and Cumulative Energy](assets/singular_spectrum.png)

### High-Frequency Tail Denoising

![Low-Rank Denoising Comparison](assets/denoising_demo.png)

---

## Key Numerical Verification

| Check | Result |
|---|---|
| **From-scratch `2×2` SVD (`eigh` only) vs. `np.linalg.svd`** | `U` err `1.33e-15` · `σ` err `9.44e-16` · `Vᵀ` err `2.22e-16` |
| **Orthonormality on `678 × 452` image** | `‖UᵀU − I‖_max = 2.55e-15` · `‖VᵀV − I‖_max = 2.78e-15` |
| **Eckart–Young–Mirsky optimality vs. ALS (`k = 20`)** | Truncated SVD `24.603960` vs. ALS `24.603960` (`gap = 0.000e+00`) |
| **Error norm identities (`k = 1…200`)** | Frobenius `√(∑_{i>k} σ_i²)` and Spectral `σ_{k+1}` both verified `True` |

### Compression Summary (`678 × 452`, `CR(k) = mn / (k(m+n+1))`)

| Rank `k` | Retained Energy | Relative Error | Parameters | Compression |
|---:|---:|---:|---:|---:|
| **1** | 90.27% | 0.3119 | 1,131 | **271.0×** |
| **5** | 97.20% | 0.1675 | 5,655 | **54.2×** |
| **10** | 98.34% | 0.1289 | 11,310 | **27.1×** |
| **20** | 99.07% | 0.0962 | 22,620 | **13.5×** |
| **50** | 99.64% | 0.0599 | 56,550 | **5.4×** |
| **100** | 99.87% | 0.0358 | 113,100 | **2.7×** |
| **200** | 99.98% | 0.0137 | 226,200 | **1.4×** |

---

## Limitations & Notes

- **Re-running image cells:** All executed outputs are preserved inline in the notebook. To re-run image sections locally, place your own `images.jpeg` and `images-color.jpeg` in the repo root (or upload them when running in Google Colab).
- **LoRA comparison:** Section 14 illustrates the *mathematical analogy* between low-rank compression (`CR = mn / (k(m+n+1))`) and LoRA parameter counts (`4096×4096` dense vs. rank-8 = `256×` fewer parameters); it does not train or benchmark a LoRA fine-tuned language model.

---

## Repository Structure

```text
svd-low-rank-approximation/
├── svd_low_rank_approximation.ipynb   # Theory, proofs, checks & demos
├── requirements.txt                   # Python dependencies
├── assets/                            # Exported figures used in this README
└── README.md
```

---

## Reproduce Locally

```bash
git clone https://github.com/bananacat12/svd-low-rank-approximation.git
cd svd-low-rank-approximation

pip install -r requirements.txt
jupyter notebook svd_low_rank_approximation.ipynb
```
