---
layout: default
title: All entries
permalink: /entries/
---

{% include nav.html %}

# All entries

<div class="cards">
{% assign sorted = site.entries | sort: "date" | reverse %}
{% for e in sorted %}
  <a class="card" href="{{ e.url | relative_url }}">
    <strong>{{ e.title }}</strong>
    <span>{{ e.date | date: "%d %b %Y" }}</span>
    <em>{{ e.summary }}</em>
  </a>
{% endfor %}
</div>
