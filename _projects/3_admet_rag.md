---
layout: page
title: ADMET-RAG
description: Multi-agent RAG pipeline that curates ADMET data out of the literature
importance: 1
category: applied
github: https://github.com/cgw0331/ADMET_RAG
---

**IITP national project, "Cognitive reasoning AI agents for automating ADMET prediction in drug discovery" (RS-2025-25445030) · research participant · 2025.07 – 2025.11**

- **Background** — ADMET and toxicity values are scattered across papers, in prose, in tables and in supplementary files, in inconsistent units and notations. Building a model on top of them means someone reads the papers by hand first.
- **My responsibilities** — I designed the curation pipeline and implemented it, and wrote the project's core-technology research design document and the implementation report for the Toxicity Converter module.
- **Action** — Collect from NCBI → preprocess PDFs and supplementary material → extract with a Text Agent and a Vision Agent in parallel, so values living in figures and tables are not lost → merge the two streams with a Coreference Agent that decides when two mentions refer to the same measurement → store the result as Structured RAG. I also implemented the Toxicity Converter, which normalizes units and notation so values from different papers are comparable.
- **Result** — The pipeline is implemented and public, and was used as the project's deliverable; I wrote the IITP interim evaluation presentation in 2025.11.
