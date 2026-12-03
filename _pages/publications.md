---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% assign papers = site.publications | sort: 'date' | reverse %}
{% for paper in papers %}
  {% assign year = paper.date | date: "%Y" %}
  {% assign year = paper.conference_year | default: year %}
  {% if year != previous_year %}<h2>{{ year }}</h2>{% endif %}
  <p><strong>{% if paper.paperurl %}<a href="{{ paper.paperurl }}">{{ paper.title }}</a>{% else %}{{ paper.title }}{% endif %}</strong><br>
  {{ paper.authors }}<br>
  <em>{{ paper.venue }}</em></p>
  {% assign previous_year = year %}
{% endfor %}
