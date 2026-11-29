---
layout: page
title: MMO-VAE
description: Mask-guided multi-objective optimization over a SELFIES VAE latent space
importance: 2
category: research
github: https://github.com/cgw0331/MMO-VAE
---

**Biomedical Data Science Lab, Kangwon National University · M.S. then Ph.D. · first author**

Submitted to **BMC Bioinformatics** (second revision submitted, awaiting the editor's decision; one reviewer recommended acceptance). Grew out of my master's thesis and became a [domestic patent application]({{ '/publications/' | relative_url }}).

- **Background** — A drug candidate has to satisfy several things at once: bind its target, look like a drug (QED), and be synthesizable (SA). Optimizing a VAE latent space for all of them at the same time makes the objectives fight each other, because every latent dimension is pushed by every objective regardless of whether it has anything to do with that property.
- **My responsibilities** — I designed the method, ran the experiments and wrote the paper as first author.
- **Action** —
  - *Representation.* SELFIES instead of SMILES, so that every string the decoder emits is a valid molecule and the optimizer never wastes steps on syntax.
  - *Mask pooling layer.* A learnable mask over latent dimensions, one per property, trained with Gumbel-Softmax so it stays discrete but differentiable. Feeding the raw logits made training diverge whenever the sigmoid saturated, so I feed the odds instead.
  - *Optimization.* Rather than multiplying by the binary mask — which zeroes out dimensions entirely and throws away relationships the mask has not learned yet — I use the odds as **per-coordinate weights on the gradient**, so informative dimensions move further while every dimension still moves.
- **Result** — Mask-guided optimization beat both the unweighted baseline and random weighting on every objective tested, on BCL-2 / BCL-W / BCL-XL jointly and on BCL-2 together with QED and SA. Adding the drug-likeness objectives also produced structurally simpler molecules than optimizing affinity alone. Code is public.
