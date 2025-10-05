# RSVD for Scalable Portfolio Optimization

Randomized SVD (RSVD) as a **low-rank covariance estimator** for large long-only mean–variance portfolios.  
Goal: improve **spectral conditioning** and **compute time** without sacrificing out-of-sample performance.

> **Paper:** _Low-Rank Covariance Estimation via Randomized SVD for Scalable Portfolio Optimization_  
> **Author:** Anthony Storer (Northwood University)  
> **Preprint:** (https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5347115) • **DOI:** (http://dx.doi.org/10.2139/ssrn.5347115 )

---

## 1) Key Idea 

Given demeaned returns \(R \in \mathbb{R}^{T \times N}\), sample covariance \(\Sigma = \tfrac{1}{T}R^\top R\).

- Compute an RSVD basis \(Q \in \mathbb{R}^{N \times k}\) using oversampling \(p\) and power iterations \(q\).
- Project \(\Sigma\) to rank \(k\):
\[
\widehat{\Sigma}_{\text{RSVD}} \;=\; Q\big(Q^\top \Sigma Q\big)Q^\top .
\]
- This preserves PSD and **improves the effective condition number** on the active subspace:
\[
\kappa\big(\widehat{\Sigma}_{\text{RSVD}}|_{\operatorname{range}(Q)}\big) \;\le\; \kappa(\Sigma|_{\operatorname{range}(Q)}).
\]

We compare RSVD against: Sample, Ledoit–Wolf, and a deterministic rank-\(k\) baseline (PCA or truncated SVD).

---

## 2) Results Summary (what to expect)

- **Stability/conditioning:** RSVD produces well-conditioned QPs and faster solves on large universes.
- **Performance:** OOS Sharpe is typically **on par** with deterministic rank-\(k\) and shrinkage.
- **Compute:** Wall-clock improves as \(N\) grows due to smaller projected problems.

> Full tables/figures are reproducible via the scripts below.

---

## 3) Repo Structure


