---
layout: page
lang: es
permalink: /talk/
title: Charlas
description: Charlas y presentaciones en congresos realizadas por Jorge Acuña y los miembros del HSE Lab. Para conocer otras presentaciones de proyectos, consulta mi <a href="/assets/pdf/Jorge_Acuna_CV_November_2026.pdf">CV haciendo clic AQUÍ</a>.
nav: true
nav_order: 3
---


<!-- pages/talks.md -->
<p>¿Buscas los seminarios que organizamos? Visita el <a href="/seminars/"><strong>Ciclo de Seminarios del HSE Lab</strong></a>.</p>

<div class="talks">
{% if site.talks != blank -%} 
<div class="table-responsive">
    <table class="table table-sm table-borderless">
    {%- assign talks = site.talks | reverse -%} 
    {% for item in talks %} 
    <tr>
        {% assign m = item.date | date: "%-m" | minus: 1 %}
    <th scope="row">{{ item.date | date: "%-d" }} {{ site.data.i18n.es.months[m] }} {{ item.date | date: "%Y" }}</th>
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
<p>Aún no hay charlas...</p>
{%- endif %} 
</div>
