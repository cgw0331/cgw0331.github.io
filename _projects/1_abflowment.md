---
layout: page
title: AbFlowment
description: Flow Matching for antigen-specific CDR-H3 design, aligned to Rosetta binding energy
importance: 1
category: research
---

**Biomedical Data Science Lab, Kangwon National University · Ph.D. researcher · 2025.05 – present · first author**

Accepted as a poster at [ACM SAC 2027]({{ '/publications/' | relative_url }}) (42nd ACM Symposium on Applied Computing, Gwangju).

- **Background** — Antibody design models generate a CDR-H3 loop for a given antigen, but a loop that looks plausible to the model is not necessarily a loop that binds. Most generators are trained to reproduce the data distribution and never see a binding-energy signal, so sequence likelihood and actual affinity come apart.
- **My responsibilities** — I designed and implemented both stages of the model and wrote the paper as first author, with Riwon Heo, Byung-ju Kim and my then-advisor Chihyun Park.
- **Action** —
  - *Stage 1, conditional generation.* A Flow Matching model that takes the antigen–antibody context as its condition and generates the amino-acid sequence, Cα coordinates and residue orientation **together** rather than in separate passes. Instead of starting the flow from noise, I initialize the source distribution from antibody priors (antibody-informed source initialization), so the trajectory begins somewhere already antibody-shaped.
  - *Stage 2, alignment.* I treat Rosetta ΔG as a reward and align the flow to it with InfoNCA, a noise-contrastive preference objective. This is the part that ties the generator to a physical oracle rather than to its own likelihood.
- **Result** — Accepted as a poster at ACM SAC 2027. The same work won the Future Research Award (미래연구상) at the 2026 K-DATA SCIENCE Conference.
