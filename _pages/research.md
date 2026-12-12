---
layout: page
title: research
permalink: /research/
description: Projects I have worked on, each with videos, code and the related papers.
nav: true
nav_order: 1
---

<!-- Project cards are generated from the files in _projects/, ordered by "importance" -->
<div class="projects">
  {% assign sorted_projects = site.projects | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>
