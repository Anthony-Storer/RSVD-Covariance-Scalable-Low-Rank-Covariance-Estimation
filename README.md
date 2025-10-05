""" RSVD for Scalable Portfolio Optimization

> Randomized low-rank covariance estimation for large long-only mean–variance portfolios.

## Overview

This repository hosts code and experiments for the paper:

**“Low-Rank Covariance Estimation via Randomized SVD for Scalable Portfolio Optimization.”**  
Author: *Anthony F. Storer* (Northwood University)

We study the covariance estimator
\[
\widehat{\Sigma}_k \;=\; Q\big(Q^\top \widehat{\Sigma}\, Q\big)Q^\top, \qquad Q\in\mathbb{R}^{N\times k},
\]
where \(Q\) is obtained from a **randomized SVD** (RSVD) of the demeaned returns matrix. The projection
is PSD-preserving and improves spectral conditioning on the active subspace, stabilizing quadratic programs
for large universes. Across 3y in-sample / 1y out-of-sample rolling tests on U.S. equities, RSVD matches
deterministic rank-\(k\) baselines and shrinkage in risk-adjusted performance while **reducing compute time**.


## Key Ideas (one page)

- **Projection view.** With returns matrix \(R\in\mathbb{R}^{T\times N}\) and sample covariance \(\widehat{\Sigma}=\frac{1}{T}R^\top R\), RSVD finds an approximate top-\(k\) right-singular subspace \(Q\approx V_k\) and projects: \(\widehat{\Sigma}_k = QQ^\top \widehat{\Sigma} QQ^\top\).
- **Conditioning.** On the range of \(Q\), the restricted condition number satisfies
  \(\kappa(\widehat{\Sigma}_k)\le \kappa(\widehat{\Sigma})\) (truncation cannot worsen conditioning on the projected subspace).
- **Scalability.** For \(N\in\{500,1000,1200\}\) with long-only 10% cap, RSVD achieves similar Sharpe with **lower wall-clock** than full shrinkage pipelines.
- **Deterministic comparator.** PCA-\(k\) (or tSVD-\(k\)) is the exact projector \(V_kV_k^\top\); we keep **one** of these as a baseline and compare to **Ledoit–Wolf**.

> Positioning: RSVD is a **methods/engineering** contribution—**conditioning + speed without performance loss**—rather than a universal Sharpe boost.

## Repository Structure
