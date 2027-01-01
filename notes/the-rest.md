---
layout: default
title: "Notes"
permalink: /notes/the-rest/
---

<div class="row g-5 mb-5">
  <div class="col-md-12">
    <h1 class="h3 fw-bold border-bottom pb-3 mb-4">Collections</h1>
    <ul class="notes-index">
      {% for c in site.data.collections %}
        <li><a href="{{ site.github.url }}/notes/{{ c.slug }}/">{{ c.title }}</a></li>
      {% endfor %}
    </ul>
    <p class="mt-4"><a href="{{ site.github.url }}/notes/">&larr; Notes</a></p>
  </div>
</div>
