---
layout: default
title: "Creative Projects & Collaborations."
description: "Joint projects, shared creative experiments and collaborations with other musicians and creators."
---

<div class="pw-home">
  <section class="pw-hero pw-hero-single"><div class="pw-hero-copy">
    <p class="pw-eyebrow">Juelz PlebCore / Creative Projects & Collaborations</p><h1>Creative Projects & Collaborations.</h1>
    <p class="pw-hero-lead">Joint projects, shared creative experiments and collaborations with other musicians and creators.</p>
    <div class="pw-actions">
      <a class="pw-button" href="{{ '/creative/' | relative_url }}">Browse all Juelz PlebCore sections →</a>
      <a class="pw-button pw-button-secondary" href="{{ '/' | relative_url }}">Juelz PlebCore home</a>
    </div>
  </div></section>
  <section class="pw-section" aria-labelledby="section-reading">
    <div class="pw-section-head"><div><p class="pw-eyebrow">Creative work and resources.</p><h2 id="section-reading">Latest in Creative Projects & Collaborations.</h2></div></div>
    {% assign project_section_path = page.path | remove: '/index.md' | append: '/' %}
    {% assign project_section_posts = '' | split: '' %}
    {% for post in site.posts %}{% if post.path contains project_section_path %}{% assign project_section_posts = project_section_posts | push: post %}{% endif %}{% endfor %}
    {% assign project_section_posts = project_section_posts | sort: 'date' | reverse %}
    {% if project_section_posts.size > 0 %}
      <div class="pw-article-grid">{% for post in project_section_posts %}
        <article class="pw-article-card"><span class="pw-article-mode">Juelz PlebCore · Creative Projects & Collaborations</span><h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>{% if post.description %}<p>{{ post.description | escape }}</p>{% elsif post.excerpt %}<p>{{ post.excerpt | strip_html | truncate: 150 }}</p>{% endif %}<a class="pw-read-link" href="{{ post.url | relative_url }}">Read more →</a></article>
      {% endfor %}</div>
    {% else %}<p class="pw-section-intro">This section is ready for its first creative works and resources. New material filed here will appear automatically.</p>{% endif %}
  </section>
</div>
