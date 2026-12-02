---
layout: page
title: Projects
permalink: /projects/
nav: true
nav_order: 2
---

<div class="projects">
  <div class="row row-cols-1 row-cols-md-2">
    {% assign projects = site.projects | sort: 'importance' %}
    {% for project in projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
  </div>
</div>
