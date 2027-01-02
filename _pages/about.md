---
layout: default
title: about
permalink: /
---

{% assign cv = site.data.cv.cv %}
<div class="post jh-home">
  <div class="jh-intro">
    <div class="jh-bio">
      <h1 class="post-title">{{ cv.name }} <span class="jh-alias">Jim <span lang="zh-Hans">韩家睦</span></span></h1>
      <p class="jh-position">{{ cv.label }}</p>
      <p>I'm a graduate student at the School of Artificial Intelligence and Robotics, Xi'an University of Architecture and Technology (XAUAT). I earned my B.Eng. in Artificial Intelligence at XAUAT in 2026.</p>
      <p>My research focuses on <strong>video understanding</strong>, especially how to locate the start and end of an action in a long video. I'm also interested in how small differences in 3D motion help us tell similar actions apart, and how models handle missing or noisy information.</p>
      <p class="jh-links"><a href="{{ '/research/' | relative_url }}">Research interests</a><a href="{{ '/cv/' | relative_url }}">CV</a><a href="mailto:{{ cv.email }}">Email</a><a href="https://github.com/{{ cv.social_networks.first.username }}">GitHub</a></p>
    </div>
    <aside class="jh-portrait">
      <picture>
        <source type="image/webp" srcset="{{ '/assets/img/jiamu-profile-480.webp' | relative_url }} 480w, {{ '/assets/img/jiamu-profile-800.webp' | relative_url }} 800w" sizes="(max-width: 720px) 150px, 275px">
        <img src="{{ '/assets/img/jiamu-profile.png' | relative_url }}" alt="Portrait of Jiamu Han" loading="eager" width="480" height="478">
      </picture>
      <blockquote>
        <p>“We choose to go to the Moon in this decade and do the other things, not because they are easy, but because they are hard.”</p>
        <footer>— John F. Kennedy<br><cite>Address at Rice University on the Nation’s Space Effort, September 12, 1962</cite></footer>
      </blockquote>
    </aside>
    <section class="jh-news">
      <h2 id="news">News</h2>
      <ul class="jh-rows">
        <li><time>2026</time><span>Our paper <a href="#unitad">UniTAD</a> was accepted at <strong>CAC 2026</strong>.</span></li>
        <li><time>2026</time><span>I started my master's studies at XAUAT.</span></li>
        <li><time>2025</time><span>Our work on <a href="#campus-mobility">campus mobility</a> appeared at <strong>CICTP 2025</strong>.</span></li>
      </ul>
    </section>
  </div>
  <section>
    <div class="jh-heading">
      <h2 id="selected-publications">Selected Publications</h2>
      <a href="{{ '/publications/' | relative_url }}">Full list <span aria-hidden="true">→</span></a>
    </div>
    {% include jh-papers.liquid selected=true %}
  </section>
  {% include jh-education.liquid %}
  {% include jh-awards.liquid limit=3 %}
</div>
