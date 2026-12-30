---
layout: about
title: about
permalink: /
subtitle: M.S. Student in Intelligent Science and Technology · Xi'an University of Architecture and Technology

profile:
  align: right
  image: jiamu-profile.png
  image_circular: false

  more_info: |
    <blockquote style="
      margin: 1.25rem 0 0;
      padding: 0.15rem 0 0.15rem 1rem;
      border-left: 3px solid var(--global-theme-color);
      font-family: Georgia, 'Times New Roman', serif;
      font-size: 0.95rem;
      font-style: italic;
      line-height: 1.7;
      color: var(--global-text-color);
    ">
      <p style="margin: 0;">
        “We choose to go to the Moon in this decade and do the other things,
        not because they are easy, but because they are hard.”
      </p>
      <footer style="
        margin-top: 0.65rem;
        text-align: right;
        font-family: inherit;
        font-size: 0.82rem;
        font-style: normal;
        line-height: 1.6;
      ">
        — John F. Kennedy<br>
        <cite style="font-style: italic;">
          Address at Rice University on the Nation’s Space Effort, September 12, 1962
        </cite>
      </footer>
    </blockquote>

# Add a URL to activate a button. Empty fields stay visible but disabled.
featured_papers:
  - venue: CAC 2026
    title: "UniTAD: A Unified Temporal Reliability Framework for One-Stage Action Detection"
    authors: "<strong>Jiamu Han</strong>, Yumeng Wang*, Yuebo Meng, and Jiayi Guo"
    proceedings: Accepted to the China Automation Congress (CAC), 2026
    figures:
      - file: unitad-fig2.jpg
        alt: UniTAD framework for reliability-aware temporal action detection
        width: 2048
        height: 1053
    paper: ""
    github: ""
    website: ""
  - venue: CICTP 2025
    title: Exploring the Generative Impact of Building Layout and Functional Distribution on Campus Mobility Using Diffusion Models
    authors: "<strong>Jiamu Han</strong>, Yutian Dang, and Kaiping Wang"
    proceedings: Proceedings of the CICTP 2025
    figures:
      - file: cictp-fig1.jpg
        alt: Vectorized campus map
        width: 480
        height: 565
      - file: cictp-fig2.jpg
        alt: Building layout and distribution of points of interest
        width: 649
        height: 596
    paper: "https://doi.org/10.1061/9780784486269.260"
    github: ""
    website: ""
selected_papers: false
social: true

announcements:
  enabled: false

latest_posts:
  enabled: false
---

Hello! I am **Jiamu Han**, a master's student in **Intelligent Science and Technology** at the School of Artificial Intelligence and Robotics, Xi'an University of Architecture and Technology (XAUAT). I received my B.Eng. degree in **Artificial Intelligence** from the School of Information and Control Engineering at XAUAT in 2026.

My research interests center on **video understanding and computer vision**, especially temporal action detection and action recognition. I am interested in temporal localization, spatiotemporal representation learning, and modeling how human actions unfold over time.

I also explore **fine-grained 3D human interaction understanding** and **robust multimodal learning**, including how body-part motion, spatial relations, and incomplete multimodal evidence influence model decisions.

## Research Interests

- **Video Understanding and Temporal Action Detection:** temporal localization, action boundary modeling, long-range temporal context, and sequence modeling for untrimmed videos.
- **Action Recognition:** spatiotemporal representation learning and fine-grained recognition of human actions from visual and motion cues.
- **3D Human Interaction Understanding:** body-part kinematics, spatial relations, and motion trajectories for distinguishing fine-grained interaction mechanisms.
- **Multimodal Learning:** robustness to missing or noisy modalities, modality reliability, and temporal affective dynamics.

## selected publications

{% assign resources = 'paper,github,website' | split: ',' %}
{% assign icons = 'fa-regular fa-file,fa-brands fa-github,fa-solid fa-globe' | split: ',' %}
{% for paper in page.featured_papers %}
<div class="selected-publication">
  <div class="selected-publication__media">
    <div class="selected-publication__venue">{{ paper.venue | escape }}</div>
    <div class="selected-publication__figures">
      {% for figure in paper.figures %}
      <img class="selected-publication__image" src="{{ figure.file | prepend: '/assets/img/' | relative_url }}"
           alt="{{ figure.alt | escape }}" width="{{ figure.width }}" height="{{ figure.height }}"
           loading="lazy" decoding="async" data-zoomable tabindex="0" role="button"
           aria-label="Enlarge {{ figure.alt | escape }}"
           onkeydown="if (event.key === 'Enter' || event.key === ' ') { event.preventDefault(); this.click(); }" />
      {% endfor %}
    </div>
  </div>
  <div class="selected-publication__content">
    <div class="selected-publication__title">{{ paper.title | escape }}</div>
    <div class="selected-publication__authors">{{ paper.authors }}</div>
    <div class="selected-publication__proceedings">{{ paper.proceedings | escape }}</div>
    <div class="selected-publication__links">
      {% for resource in resources %}
        {% assign url = paper[resource] | strip %}
        {% capture label %}<i class="{{ icons[forloop.index0] }}" aria-hidden="true"></i>{{ resource | upcase }}{% endcapture %}
        {% if url != empty %}
          <a class="selected-publication__link" href="{{ url | relative_url | escape }}" target="_blank" rel="external nofollow noopener">{{ label }}</a>
        {% else %}
          <button class="selected-publication__link" type="button" disabled>{{ label }}</button>
        {% endif %}
      {% endfor %}
    </div>
  </div>
</div>
{% endfor %}

## Education

- **M.S. Student in Intelligent Science and Technology** · 2026–Present  
  School of Artificial Intelligence and Robotics, Xi'an University of Architecture and Technology, Xi'an, China.
- **B.Eng. in Artificial Intelligence** · 2022–2026  
  School of Information and Control Engineering, Xi'an University of Architecture and Technology, Xi'an, China.  
  Undergraduate thesis: *Research on Temporal Action Detection Algorithms for Video Data*.

## Honors & Awards

- **Special Prize**, 19th Shaanxi Undergraduate Excellent Graduation Project (Thesis) Competition for Automation-related Majors, 2026.
- Bronze Award, China International College Students' Innovation Competition (Main Track), 2025.
- Third Prize, 8th National College Student Embedded Chip and System Design Competition (Northwest Division), 2025.
- Silver Award, China International College Students' Innovation Competition (Main Track, Shaanxi Division), 2024.
- Bronze Award, China International College Students' Innovation Competition (Industry Track, Shaanxi Division), 2024.
- Second Prize, China Collegiate Computing Competition (Artificial Intelligence Track, Northwest Division), 2024.
