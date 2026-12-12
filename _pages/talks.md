---
layout: page
permalink: /talk/
title: Talks & Seminars
description: Conference and invited presentations, and the HSE Lab Seminar Series. For further project talks, check my <a href='https://jorgeacunam.github.io/assets/pdf/Jorge_Acuna_CV_November_2026.pdf'>CV by clicking HERE</a>.
nav: true
nav_order: 3
---


<!-- pages/talks.md -->
<p><a href="#talks">Conference &amp; invited talks</a> · <a href="#seminars">HSE Lab Seminar Series</a></p>

<h3 id="talks">Conference &amp; Invited Talks</h3>
<div class="talks">
{% if site.talks != blank -%} 
<div class="table-responsive">
    <table class="table table-sm table-borderless">
    {%- assign talks = site.talks | reverse -%} 
    {% for item in talks %} 
    <tr>
        <th scope="row">{{ item.date | date: "%b %-d, %Y" }}</th>
        <td>
        {% if item.inline -%} 
            {{ item.content | remove: '<p>' | remove: '</p>' | emojify }}
        {%- else -%} 
            <a class="talks-title" href="{{ item.url | relative_url }}">{{ item.title }}</a>
        {%- endif %} 
        </td>
        <td>
        {% if item.place -%} 
            <span class="talks-place">{{ item.place }}</span>
        {%- endif %}
        </td>
    </tr>
    {%- endfor %} 
    </table>
</div>
{%- else -%} 
<p>No talks so far...</p>
{%- endif %} 
</div>

<hr>

<h3 id="seminars">HSE Lab Seminar Series</h3>

A biweekly, hybrid brown-bag seminar (on-site at the Viña del Mar campus and online) where faculty, graduate students, and invited guests share their work in health systems engineering. The 2026 season included five sessions and more than 40 participants.

| # | Date | Speaker | Title | Poster |
|---|------|---------|-------|--------|
| 1 | Oct 15, 2026 | Joris van de Klundert (UAI) | How good can your survival model be despite a low C Index? | – |
| 2 | Oct 29, 2026 | Josefa Bravo (UAI) | Predictive Modeling of Breast Cancer Surgical Times: A Machine Learning Approach to Improve Operating Room Efficiency | [View](/assets/img/seminars/2026-10-29_bravo.jpg) |
| 3 | Nov 12, 2026 | Valeria Leiva (Universidad de los Andes) | Novel Influence Diagnostics in Multistate Models for Breast Cancer | [View](/assets/img/seminars/2026-11-12_leiva.jpg) |
| 4 | Nov 26, 2026 | Christian Araya (PUCV) | Miles de genes, pocos pacientes: el desafío de encontrar señales de severidad en pacientes con hantavirus | [View](/assets/img/seminars/2026-11-26_araya.jpg) |
| 5 | Dec 10, 2026 | Tomás Garnham (UAI) | Modelo estocástico de dos etapas para la asignación y ruteo de profesionales de la salud en atención domiciliaria | [View](/assets/img/seminars/2026-12-10_garnham.jpg) |

**Posters**

<div class="row mt-3">
  <div class="col-6 col-md-3 mb-3"><a href="/assets/img/seminars/2026-10-29_bravo.jpg"><img src="/assets/img/seminars/2026-10-29_bravo.jpg" class="img-fluid rounded z-depth-1" alt="Seminar 2 poster"></a></div>
  <div class="col-6 col-md-3 mb-3"><a href="/assets/img/seminars/2026-11-12_leiva.jpg"><img src="/assets/img/seminars/2026-11-12_leiva.jpg" class="img-fluid rounded z-depth-1" alt="Seminar 3 poster"></a></div>
  <div class="col-6 col-md-3 mb-3"><a href="/assets/img/seminars/2026-11-26_araya.jpg"><img src="/assets/img/seminars/2026-11-26_araya.jpg" class="img-fluid rounded z-depth-1" alt="Seminar 4 poster"></a></div>
  <div class="col-6 col-md-3 mb-3"><a href="/assets/img/seminars/2026-12-10_garnham.jpg"><img src="/assets/img/seminars/2026-12-10_garnham.jpg" class="img-fluid rounded z-depth-1" alt="Seminar 5 poster"></a></div>
</div>

**Photos from the last session of the season (December 10, 2026)**

<div class="row mt-3">
  <div class="col-12 col-md-4 mb-3"><a href="/assets/img/seminars/seminar_2026-12-10_1.jpg"><img src="/assets/img/seminars/seminar_2026-12-10_1.jpg" class="img-fluid rounded z-depth-1" alt="HSE Lab seminar, December 10, 2026"></a></div>
  <div class="col-12 col-md-4 mb-3"><a href="/assets/img/seminars/seminar_2026-12-10_2.jpg"><img src="/assets/img/seminars/seminar_2026-12-10_2.jpg" class="img-fluid rounded z-depth-1" alt="HSE Lab seminar, December 10, 2026"></a></div>
  <div class="col-12 col-md-4 mb-3"><a href="/assets/img/seminars/seminar_2026-12-10_3.jpg"><img src="/assets/img/seminars/seminar_2026-12-10_3.jpg" class="img-fluid rounded z-depth-1" alt="HSE Lab seminar, December 10, 2026"></a></div>
</div>
