# Small-Cluster Inference Status

Clusters: **11** countries; observations in the full model: **107**.

## Methods attempted

- **CR2_Satterthwaite** — computed. Effective df ≈ 1.00 / 1.01; corrects over-rejection with few clusters.
- **wild_bootstrap_webb** — unavailable. fwildclusterboot not installed. Install from GitHub: remotes::install_github('s3alfisc/fwildclusterboot'). Requires Rtools on Windows.

## Interpretation

With only 11 clusters and highly unbalanced cluster sizes, asymptotic cluster-robust standard errors are known to over-reject. The CR2 + Satterthwaite correction (Pustejovsky & Tipton 2018) directly addresses this by producing effective degrees of freedom that reflect the limited independent information in the 11-cluster sample. The wild-cluster bootstrap (Cameron, Gelbach & Miller 2008; MacKinnon & Webb 2017) provides a non-asymptotic reference for the same coefficients.

## What is reported

- `outputs/tables/twfe_focal_coefs.csv` — asymptotic country-clustered SEs (reference).
- `outputs/tables/small_cluster_inference.csv` — only methods that were successfully computed.
- Methods listed as `unavailable` or `failed` above were **not** run; no results are fabricated for them.
