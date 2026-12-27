---
layout: default
title: "Notes"
permalink: /notes/the-rest/
---

<div class="row g-5 mb-5">
  <div class="col-md-12">
    <h1 class="h3 fw-bold border-bottom pb-3 mb-4">Collections</h1>
    {% for c in site.data.collections %}
      <h2 class="h4 mt-4"><a href="{{ site.github.url }}/notes/{{ c.slug }}/">{{ c.title }}</a></h2>
    {% endfor %}

    <h2 class="h3 fw-bold border-bottom pb-3 mb-4 mt-5">All Notes</h2>
    {% if site.posts.size == 0 %}
      <p>No notes yet.</p>
    {% endif %}
    {% for post in site.posts %}
      <p>
        <a href="{{ site.github.url }}{{ post.url }}" class="fw-bold">{{ post.title }}</a>
        <span class="text-muted"> - {{ post.date | date: "%B %-d, %Y" }}</span>
        {% if post.excerpt %}<br>{{ post.excerpt | strip_html | truncatewords: 40 }}{% endif %}
      </p>
    {% endfor %}
  </div>
</div>
