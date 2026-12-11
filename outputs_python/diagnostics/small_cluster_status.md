# Small-Cluster Inference Status

Clusters: **11** countries; observations in the full model: **107**.

## Methods attempted

- **CR2_Satterthwaite** - computed. Effective df approx 3.12 / 4.70; corrects over-rejection with few clusters.
- **wild_bootstrap_webb** - failed. ImportError: wildboottest() requires the optional `wildboottest` package. Install it with `pip install wildboottest`.. Install with: pip install wildboottest

## Interpretation

With only 11 clusters, asymptotic cluster-robust standard errors are known to over-reject. CR2 + Satterthwaite (Pustejovsky & Tipton 2018) produces effective degrees of freedom that reflect the limited independent information in the sample. The wild cluster bootstrap (Cameron, Gelbach & Miller 2008; MacKinnon & Webb 2017) provides a non-asymptotic reference for the same coefficients. Methods listed as `unavailable` or `failed` were not run and no results are fabricated for them.