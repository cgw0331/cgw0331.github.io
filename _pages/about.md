---
layout: default
title: about
permalink: /
description: GeonWoo Choi — Ph.D. student at the DAMI Lab, Kangwon National University. Generative models aligned to physical objectives.
---

{% include home_style.liquid %}

<div class="home">
<div class="home-hero">
<div class="h-eyebrow">Ph.D. student · DAMI Lab · Kangwon National University</div>
<h1>GeonWoo <span>Choi</span></h1>
<p class="h-highlight">I am first author on every paper I have written, and they are all about one problem: making a generative model satisfy several hard objectives at once, judged by an external oracle rather than by the model's own likelihood.</p>
<p class="h-lead">I joined the Biomedical Data Science Lab as a second-year undergraduate in 2020 and stayed through my master's into my Ph.D., working on de novo molecule and antibody design. I am now in the <a href="https://kyeongpil.com/" target="_blank" rel="noopener">DAMI Lab</a>, advised by Kyeongpil Kang. My most recent work, <a href="{{ '/projects/1_abflowment/' | relative_url }}">AbFlowment</a>, aligns a conditional Flow Matching model for CDR-H3 design to Rosetta ΔG and was accepted as a poster at ACM SAC 2027. I am now extending reward- and preference-based alignment from molecules to LLM agents.</p>
<div class="h-actions">
<a class="h-btn primary" href="{{ '/publications/' | relative_url }}"><i class="fa-solid fa-book"></i> Publications</a>
<a class="h-btn" href="{{ '/projects/' | relative_url }}"><i class="fa-solid fa-flask"></i> Projects</a>
<a class="h-btn" href="https://github.com/cgw0331" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> GitHub</a>
<a class="h-btn" href="{{ '/ko/' | relative_url }}"><i class="fa-solid fa-language"></i> 한국어</a>
</div>
</div>

<section>
<h2 class="h-label">Research</h2>
<div class="h-grid">
<div class="h-card"><div class="h-icon"><i class="fa-solid fa-compass"></i></div><h3>Core</h3><p>Reward- and preference-based alignment of generative models. Multi-objective optimization when the objectives conflict. Flow Matching and diffusion.</p></div>
<div class="h-card"><div class="h-icon"><i class="fa-solid fa-diagram-project"></i></div><h3>Extending into</h3><p>LLM agents — retrieval-augmented generation, agent memory, tool use, multi-agent systems, and reward- and preference-based agent alignment.</p></div>
<div class="h-card"><div class="h-icon"><i class="fa-solid fa-atom"></i></div><h3>Applied so far</h3><p>De novo molecule and protein design — antibody CDR-H3 generation, multi-objective molecule generation, coupling generators to external oracles.</p></div>
</div>
</section>

<section>
<h2 class="h-label">Selected publications</h2>
<ul class="h-pubs">
<li><span class="venue">Under review</span><span><span class="t">MMO-VAE: Mask-guided Multi-objective Optimization for De Novo Drug Design</span><span class="m">BMC Bioinformatics · first author · second revision submitted</span></span></li>
<li><span class="venue">ACM SAC 2027</span><span><span class="t">AbFlowment: Binding-Energy-Aligned Flow Matching for Antigen-Specific CDR-H3 Design</span><span class="m">Poster accepted · first author · Gwangju, Korea</span></span></li>
<li><span class="venue">DB Research</span><span><span class="t">A deep generative model for de novo drug design based on Thompson sampling</span><span class="m">데이타베이스연구 38(3), pp. 47–61, 2022 · first author · KCI</span></span></li>
</ul>
<p style="margin-top:1rem"><a href="{{ '/publications/' | relative_url }}">All publications and the patent application →</a></p>
</section>

<section>
<h2 class="h-label">Education</h2>
<ul class="h-timeline">
<li class="now"><div class="h-when">2025.03 – present</div><h3><a href="{{ '/phd/' | relative_url }}">Ph.D. student, Data Science</a></h3><p>Kangwon National University · advisor Kyeongpil Kang · GPA 4.44 / 4.5 · coursework expected to complete 2027.02</p></li>
<li><div class="h-when">2023.03 – 2025.02</div><h3><a href="{{ '/ms/' | relative_url }}">M.S., Bigdata Medical Convergence</a></h3><p>Kangwon National University · AI Software · GPA 4.25 / 4.5</p></li>
<li class="now"><div class="h-when">Present</div><h3><a href="https://kyeongpil.com/" target="_blank" rel="noopener">DAMI Lab</a></h3><p>Data Analytics &amp; Machine Intelligence Lab, Kangwon National University · advisor Kyeongpil Kang</p></li>
<li><div class="h-when">From 2020.08</div><h3>Biomedical Data Science Lab</h3><p>Joined as an undergraduate researcher and stayed through the master's and into the Ph.D.</p></li>
<li><div class="h-when">2019.03 – 2023.02</div><h3><a href="{{ '/bs/' | relative_url }}">B.S., Computer and Communications Engineering</a></h3><p>Kangwon National University · GPA 4.31 / 4.5 · ranked 4th of 118</p></li>
</ul>
</section>

<section>
<h2 class="h-label">Awards</h2>
<ul class="h-awards">
<li><time>2026.09</time><span>Future Research Award (미래연구상), 2026 K-DATA SCIENCE Conference</span></li>
<li><time>2025.09</time><span>Creative Research Award (창의연구상), 2025 K-DATA SCIENCE Conference, Daegu</span></li>
<li><time>2024 fall</time><span>Glocal Research Activity Scholarship, Dept. of Computer Engineering, Kangwon National University</span></li>
<li><time>2022</time><span>Outstanding Outcome, industry-academia project programme, KNU SW-Oriented University Programme</span></li>
</ul>
</section>

<section>
<h2 class="h-label">Selected projects</h2>
<div class="h-grid">
{% assign home_projects = site.projects | where_exp: "p", "p.category != 'fun'" | sort: "importance" %}
{% for project in home_projects limit: 4 %}
<a class="h-card" href="{{ project.url | relative_url }}"><span class="h-tag">{{ project.category }}</span><h3>{{ project.title }}</h3><p>{{ project.description }}</p></a>
{% endfor %}
</div>
</section>

<section>
<h2 class="h-label">Latest posts</h2>
{% if site.posts.size > 0 %}
<ul class="h-posts">
{% for post in site.posts limit: 5 %}
<li><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>
{% else %}
<p class="h-empty">Nothing here yet.</p>
{% endif %}
</section>
</div>
