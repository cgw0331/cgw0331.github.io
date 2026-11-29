---
layout: page
title: Combining generative experts
description: When does averaging several property experts actually help?
importance: 3
category: research
---

**Kangwon National University Anchor Research Bridge programme (selected) · exploratory study · 2026.10 – present**

- **Background** — If you have one generative expert per property — fold confidence, thermostability, solubility — the obvious move is to average their distributions and sample from the consensus. But minimizing the distance between teacher distributions is not the same problem as getting one finished sequence past several oracles at once, and the literature tends to treat them as if they were.
- **My responsibilities** — My own exploratory project: I framed the question, designed the comparison and ran it.
- **Action** — I made joint satisfaction of multiple oracle conditions by the *same* sequence the primary metric, rather than distributional agreement. Then, under a fixed generation budget, I compared three strategies — a single strong expert, a fixed geometric-mean (GEO) consensus of the expert distributions, and per-context expert selection — on joint success rate and on generation plus evaluation cost.
- **Result** — Fixed consensus did not give a consistent gain over the strongest single expert. That negative result moved the work toward Flow/Diffusion-based distribution synthesis, and made clear that the next experiment has to separate the effect of combining distributions from the effect of simply turning up guidance strength. Unpublished; in progress.
