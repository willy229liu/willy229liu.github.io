---
layout: page
title: Portfolio
permalink: /projects/
description: Selected work in systems performance, computer graphics, and game development.
nav: true
nav_order: 3
display_categories: [Course Projects, Indie Game, Work, Academic, Contest]
horizontal: false
---

<!-- pages/projects.md -->
<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  {% if category == "Course Projects" %}
    <section aria-labelledby="course-projects">
      <div class="course-heading">
        <h2 id="course-projects">Course projects</h2>
        <a href="{{ '/cv/' | relative_url }}#education">UW–Madison · Fall 2026 coursework &rarr;</a>
      </div>
      <div class="course-grid">
        {% for project in sorted_projects %}
          <a href="{{ project.url | relative_url }}" class="course-card">
            <span class="course-code">{{ project.course }}</span>
            <h3>{{ project.title }}</h3>
            <p>{{ project.description }}</p>
            {% include course-chart.liquid chart=project.chart %}
            <span class="course-link">View project &rarr;</span>
          </a>
        {% endfor %}
      </div>
    </section>
    {% continue %}
  {% endif %}
  <a id="{{ category }}" href="#{{ category }}">
    <h2 class="category">{{ category }}</h2>
  </a>
  <!-- Generate cards for each project -->
  {% if page.horizontal %}
  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}

{% else %}

<!-- Display projects without categories -->

{% assign sorted_projects = site.projects | sort: "importance" %}

  <!-- Generate cards for each project -->

{% if page.horizontal %}

  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>
