---
layout: page
title: CV
permalink: /cv/
description: Funded projects, teaching and technical skills. The full CV is a PDF.
nav: true
nav_order: 4
---

{% include sub_style.liquid %}

<p><a class="btn btn-sm z-depth-0" role="button" href="{{ '/assets/pdf/cv.pdf' | relative_url }}" target="_blank" style="border:1px solid var(--global-divider-color);border-radius:10px;padding:0.5rem 1rem;font-weight:600"><i class="fa-solid fa-file-pdf"></i> Download the full CV (PDF, Korean)</a></p>

This page lists the parts of my CV that are not publications. For papers, the conference talks and the patent application, see [publications]({{ '/publications/' | relative_url }}); for what each project actually involved, see [projects]({{ '/projects/' | relative_url }}).

## Funded research projects

**Nanobody multimodal foundation model and Flow Matching-based property optimization** · 2026.03 – present
National Research Foundation of Korea, Core Research (Type B) · research participant
Proposal submitted 2025.12, selected, agreement signed 2026.03. I wrote and reviewed section **[B-2], the second-year research plan, on my own**, and that proposal was funded. It covers a sequence-input multimodal foundation model coupled to a folding predictor, a binding-affinity regression model trained on Boltz-2 proxy labels, CDR loop optimization that corrects the Flow Matching vector field with classifier guidance, and the third-year roadmap for integrating a weighted multi-property energy function.

**Cognitive reasoning AI agents for automating ADMET prediction in drug discovery** · 2025.07 –
Ministry of Science and ICT / IITP, Human-Centered Next-Generation Challenge AI Technology Development · RS-2025-25445030 · research participant
I wrote the core-technology research design document and the implementation report for the Toxicity Converter, and designed and built the [ADMET-RAG pipeline]({{ '/projects/3_admet_rag/' | relative_url }}). I also wrote the IITP interim evaluation presentation (2025.11).

**Chemical latent space for generating compounds with desired properties** · 2022.04 – 2022.11
KNU SW-Oriented University Programme, industry-academia project with UBLBio · **student lead**
Selected as an outstanding outcome of the 2022 programme. [Details]({{ '/projects/6_chemical_latent_space/' | relative_url }}).

## Teaching

**Invited lectures**

- *Generative AI models and AI methods for antibody generation* — staff training, Chuncheon Bioindustry Foundation, 2026.09.18. Sole lecturer, 62 slides.
- Generative AI session, AI Health-Tech practical skills OJT, Smart Green Industrial Complex, 2025.09.

**Teaching assistant**

- Data Utilization Programming (Data Security and Utilization) — 2026 spring and summer terms, TA scholarship
- Understanding and Using Python — 2022 spring, 2022 fall, 2023 spring (grading and lab support)

**Mentoring**

- Graduate–undergraduate mentor, College of IT mentoring programme, Kangwon National University, 2025.11

## Technical skills

| | |
|---|---|
| **Generative models** | VAE · Diffusion (DDPM, score-based) · Flow Matching · Optimal Transport (Kantorovich, Brenier, Rectified Flow) · Bayesian inference |
| **Alignment & optimization** | Multi-objective optimization · Pareto front analysis · Preference optimization · Noise Contrastive Alignment (InfoNCA) · Classifier guidance · Thompson sampling |
| **Molecules & proteins** | SMILES / SELFIES · antibody CDR-H3 design · Rosetta ΔG · Boltz-2 · analysis of DiffAb / IgGM / AbDPO / RFDiffusion · PDB structure handling |
| **LLMs & agents** | RAG · Structured RAG · multi-agent pipelines · automated literature curation |
| **Clinical & statistics** | Survival analysis (Cox, RSF, DeepSurv, log-rank) · multiple-testing correction (FDR, Nadeau–Bengio) · radiomics (PyRadiomics) · CT / NRRD processing |
| **Tools** | Python · PyTorch · scikit-survival · lifelines · XGBoost · RDKit · SimpleITK · batch execution on Linux servers |

## Code

- [MMO-VAE](https://github.com/cgw0331/MMO-VAE) — reference implementation for the BMC Bioinformatics submission
- [ADMET_RAG](https://github.com/cgw0331/ADMET_RAG) — multi-agent literature curation pipeline
- [All repositories]({{ '/repositories/' | relative_url }})
