---
layout: page
title: Thompson sampling VAE
description: My first journal paper, written as an undergraduate
importance: 5
category: research
---

**Biomedical Data Science Lab · undergraduate researcher · first author · published 2022.12**

Published in *DATABASE RESEARCH* 38(3), pp. 47–61 (Database Society, KIISE; KCI-indexed). An earlier version, with only binding affinity as the objective, appeared at KDBC 2021.

- **Background** — A VAE can generate new SMILES, but molecules that sit close together in its latent space do not necessarily share properties, so searching that space for a good drug candidate is unreliable. The KDBC 2021 version attached a binding-affinity predictor to the VAE and trained both together; it handled one objective and had no principled way to balance several.
- **My responsibilities** — First author on both papers: model, experiments, manuscript, and the reviewer response.
- **Action** — Added Thompson sampling on top of the VAE, so that the choice of where to search next is drawn from a posterior over expected reward rather than from a fixed rule, and used the model's own generated molecules as data augmentation to update that posterior.
- **Result** — Published as a first-author KCI journal paper with eight authors. Targets were the BCL-2 family. In the earlier KDBC version, binding affinity rose from about 5.5 to 7.0 over 200 search iterations, and the five decoded molecules scored 9.0–9.8 on an independent affinity model against the predictor's 8.3–9.1, which is how I checked the predictor was not just fooling itself.
