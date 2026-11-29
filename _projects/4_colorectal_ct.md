---
layout: page
title: Muscle CT radiomics for colorectal cancer survival
description: Which muscle features actually predict overall survival, and which do not
importance: 2
category: applied
---

**Joint study with Gangnam Severance Hospital · sole analyst, from preprocessing through reporting · 2026.05 – present**

- **Background** — Body composition measured on abdominal CT is known to relate to survival in colorectal cancer, but it is usually reduced to two numbers (SMI, SMD). Whether the texture of the muscle carries additional prognostic signal was an open question for the clinical team.
- **My responsibilities** — I was the only analyst: preprocessing, feature extraction, modelling, validation and the written reports.
- **Action** —
  - Extracted 4,112 PyRadiomics features from L3 abdominal CT muscle masks for 1,087 colorectal cancer patients, across three regions — whole muscle, low-attenuation muscle (LAMA) and normal-attenuation muscle (NAMA) — plus the differences between them.
  - Compared 16 feature-selection methods against 6 survival models (Cox, LASSO, ElasticNet, Random Survival Forest, XGBoost, DeepSurv) exhaustively, fitting selection inside each training fold so that no information leaked from the test fold.
  - Validated with 5-fold cross-validation repeated 20 times, a Nadeau–Bengio corrected t-test for the repeated-fold dependence, and Benjamini–Hochberg FDR across the comparison grid.
- **Result** — Overall-survival C-index rose from 0.605 for the SMI+SMD baseline to 0.657–0.663 with RSF (p = 0.013–0.030). Wavelet-GLCM texture features of the low-attenuation (fat-infiltrated) muscle region carried the signal, and the clinical PI confirmed this is physiologically plausible. External-cohort validation is in preparation. In the preceding stage, on 193 clinical, nutritional and body-composition features, I showed numerically that radiomics added nothing, and wrote the first analysis report alone — 5 main sections plus 5 appendices, 48 pages. Reporting a null result was the right call there; it is what sent the project toward texture features.
