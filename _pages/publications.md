---
layout: page
permalink: /publications/
title: publications
description: Publications in machine learning, robotics, and computer vision.
nav: true
nav_order: 2
---

{% assign citation_papers = site.data.citations.papers %}
{% if citation_papers %}
  {% assign total_citations = 0 %}
  {% assign paper_count = 0 %}
  {% for entry in citation_papers %}
    {% assign total_citations = total_citations | plus: entry[1].citations %}
    {% assign paper_count = paper_count | plus: 1 %}
  {% endfor %}
  <p class="mb-3" style="font-size: 0.95rem; color: var(--global-text-color-light);">
    <strong style="color: var(--global-text-color);">{{ total_citations }}</strong> citations &middot;
    <strong style="color: var(--global-text-color);">{{ paper_count }}</strong> papers{% if site.data.citations.metadata.last_updated %} &middot;
    Updated {{ site.data.citations.metadata.last_updated | date: "%b %Y" }}{% endif %}
    {% if site.data.socials.scholar_userid %}(via <a href="https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid }}" target="_blank" rel="noopener">Google Scholar</a>){% endif %}
  </p>
{% endif %}

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
