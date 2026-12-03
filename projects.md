---
layout: page
title: Projects
order: 2
---

<style>
  .article--page {
    width: 100%;
  }

  .projects-list {
    margin-top: 1rem;
  }

  .project-card {
    padding: 1.5rem 0 2.25rem;
    border-bottom: 1px solid rgba(70, 65, 42, 0.16);
  }

  .project-card:first-child {
    padding-top: 0.25rem;
  }

  .project-card:last-child {
    border-bottom: none;
    padding-bottom: 0;
  }

  .project-card__header {
    margin-bottom: 0.75rem;
  }

  .project-card__title-row {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    gap: 0.5rem 0.9rem;
    margin-bottom: 0.25rem;
  }

  .project-card__title {
    margin: 0;
  }

  .project-card__period {
    font-size: 0.9rem;
    color: rgba(70, 65, 42, 0.72);
    font-weight: 600;
  }

  .project-card__subtitle {
    margin: 0 0 0.75rem;
    font-style: italic;
    color: rgba(70, 65, 42, 0.85);
  }

  .project-badges {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem;
    margin-bottom: 1rem;
  }

  .project-badge {
    display: inline-flex;
    align-items: center;
    gap: 0.35rem;
    padding: 0.2rem 0.7rem;
    border-radius: 999px;
    font-size: 0.78rem;
    font-weight: 600;
    line-height: 1.4;
    border: 1px solid transparent;
  }

  .project-badge--ongoing {
    background: rgba(46, 125, 50, 0.13);
    border-color: rgba(46, 125, 50, 0.32);
    color: #1f5c24;
  }

  .project-badge--finished {
    background: rgba(70, 65, 42, 0.1);
    border-color: rgba(70, 65, 42, 0.24);
    color: #46412a;
  }

  .project-badge--students-open {
    background: rgba(91, 91, 255, 0.12);
    border-color: rgba(91, 91, 255, 0.32);
    color: #3636cc;
  }

  .project-badge--students-closed {
    background: rgba(70, 65, 42, 0.06);
    border-color: rgba(70, 65, 42, 0.18);
    color: rgba(70, 65, 42, 0.75);
  }

  .project-card__summary p {
    text-align: justify;
  }

  .project-card__figure {
    margin: 1.25rem auto;
    max-width: 380px;
    padding: 0.75rem;
    background: #ffffff;
    border: 1px solid rgba(70, 65, 42, 0.14);
    border-radius: 10px;
    text-align: center;
  }

  .project-card__figure img {
    display: block;
    margin: 0 auto;
    max-width: 100%;
    height: auto;
  }

  .project-card__section-title {
    margin: 1.25rem 0 0.45rem;
  }

  .project-milestones {
    margin-top: 0.25rem;
    margin-bottom: 1.25rem;
    padding-left: 1.25rem;
  }

  .project-milestones li {
    margin-bottom: 0.45rem;
  }

  .project-funding {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.85rem 1.25rem;
    padding: 0.9rem 1.1rem;
    margin: 1.25rem 0 1rem;
    background: rgba(70, 65, 42, 0.06);
    border: 1px solid rgba(70, 65, 42, 0.13);
    border-radius: 8px;
  }

  .project-funding__text {
    flex: 1 1 280px;
    font-size: 0.92rem;
  }

  .project-funding__text p {
    margin: 0;
    padding: 0;
  }

  .project-funding__logos {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.5rem;
    flex-shrink: 0;
  }

  .project-funding__logo {
    flex-shrink: 0;
    background: #ffffff;
    padding: 0.35rem 0.6rem;
    border-radius: 6px;
    border: 1px solid rgba(70, 65, 42, 0.1);
  }

  .project-funding__logo img {
    display: block;
    width: auto;
    height: 38px;
    max-width: 160px;
    object-fit: contain;
  }

  .project-keywords {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem;
    margin-top: 0.75rem;
  }

  .project-keyword {
    font-size: 0.76rem;
    padding: 0.15rem 0.6rem;
    border-radius: 6px;
    background: rgba(70, 65, 42, 0.08);
    color: rgba(70, 65, 42, 0.85);
  }
</style>

<div class="projects-list">
  {% for project in site.data.projects %}
  <article class="project-card" id="{{ project.id }}">
    <header class="project-card__header">
      <div class="project-card__title-row">
        <h2 class="project-card__title">{{ project.title }}</h2>
        {% if project.period %}
        <span class="project-card__period">{{ project.period }}</span>
        {% endif %}
      </div>

      {% if project.subtitle %}
      <p class="project-card__subtitle">{{ project.subtitle }}</p>
      {% endif %}

      <div class="project-badges">
        {% if project.status == "ongoing" %}
        <span class="project-badge project-badge--ongoing">● Ongoing</span>
        {% else %}
        <span class="project-badge project-badge--finished">✓ Finished</span>
        {% endif %}

        {% if project.looking_for_students %}
        <span class="project-badge project-badge--students-open">
          {{ project.students_note | default: "Looking for students" }}
        </span>
        {% endif %}
      </div>
    </header>

    {% if project.summary %}
    <div class="project-card__summary">
      {{ project.summary | markdownify }}
    </div>
    {% endif %}

    {% if project.image %}
    <figure class="project-card__figure">
      <img src="{{ site.baseurl }}{{ project.image }}" alt="{{ project.image_alt | default: project.title | escape }}" />
    </figure>
    {% endif %}

    {% if project.milestones and project.milestones.size > 0 %}
    <h4 class="project-card__section-title">Outputs, Deliverables &amp; Milestones</h4>
    <ul class="project-milestones">
      {% for item in project.milestones %}
      <li>{{ item | markdownify | remove: '<p>' | remove: '</p>' }}</li>
      {% endfor %}
    </ul>
    {% endif %}

    {% if project.funding %}
    <div class="project-funding">
      <div class="project-funding__text">
        <strong>Funding &amp; Partners:</strong> {{ project.funding | markdownify | remove: '<p>' | remove: '</p>' }}
      </div>
      {% if project.funding_logos and project.funding_logos.size > 0 %}
      <div class="project-funding__logos">
        {% for logo in project.funding_logos %}
        <div class="project-funding__logo">
          <img src="{{ site.baseurl }}{{ logo.src }}" alt="{{ logo.alt | default: 'Funding agency logo' | escape }}" />
        </div>
        {% endfor %}
      </div>
      {% elsif project.funding_logo %}
      <div class="project-funding__logo">
        <img src="{{ site.baseurl }}{{ project.funding_logo }}" alt="{{ project.funding_logo_alt | default: 'Funding agency logo' | escape }}" />
      </div>
      {% endif %}
    </div>
    {% endif %}

    {% if project.keywords and project.keywords.size > 0 %}
    <div class="project-keywords" aria-label="Project keywords">
      {% for kw in project.keywords %}
      <span class="project-keyword">{{ kw }}</span>
      {% endfor %}
    </div>
    {% endif %}
  </article>
  {% endfor %}
</div>
