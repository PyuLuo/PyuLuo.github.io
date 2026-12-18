---
layout: scholar
permalink: /
title: About
description: "Pengyu Luo studies sampling algorithms for large language models and diffusion models at Columbia University."
redirect_from:
  - /about/
  - /about.html
---

<div class="intro">
  <img src="{{ site.baseurl }}/images/{{ site.author.avatar }}" alt="Pengyu Luo" width="192" height="192" fetchpriority="high">
  <div class="identity">
    <h1>Pengyu Luo</h1>
    <p class="affiliation">M.A. candidate in Statistics, Columbia University</p>
  </div>
  <p class="bio">I study efficient sampling for generative models. For large language models, I design speculative decoding algorithms that speed up generation while preserving the target distribution. For diffusion models, I study how guidance and discretization affect sampling accuracy.</p>
  {% include scholar-contact.html %}
</div>

<section id="papers">
  <div class="section-heading">
    <h2>Selected Papers</h2>
    <a href="{{ site.baseurl }}/publications/">All papers and projects <span aria-hidden="true">→</span></a>
  </div>
  {% include scholar-papers.html %}
</section>

<section id="research">
  <h2>Research Experience</h2>
  {% include scholar-research.html %}
</section>

<section id="education">
  <h2>Education</h2>
  {% include scholar-education.html %}
</section>

<section id="teaching">
  <h2>Teaching</h2>
  {% include scholar-teaching.html %}
</section>
