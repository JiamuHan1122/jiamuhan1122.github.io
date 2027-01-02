---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 5
---

{% assign cv = site.data.cv.cv %}
<div class="jh-cv">
  <p><strong>{{ cv.name }}</strong> · {{ cv.location }} · <a href="mailto:{{ cv.email }}">{{ cv.email }}</a></p>
  <p>{{ cv.summary }}</p>
  {% include jh-education.liquid %}
  <div class="jh-heading">
    <h2 id="publications">Publications</h2>
    <a href="{{ '/publications/' | relative_url }}">Figures and links <span aria-hidden="true">→</span></a>
  </div>
  {% include jh-papers.liquid compact=true %}
  {% include jh-awards.liquid %}
</div>
