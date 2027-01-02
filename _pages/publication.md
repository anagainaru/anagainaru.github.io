---
permalink: /publication/
layout: single
title: Publications
author_profile: true
toc: false
classes: wide
date: Jan 2027
---

For a complete list of publications visit my [google scholar](https://scholar.google.com/citations?user=YR3x8gkAAAAJ&hl=en) or [dblp](https://dblp.org/pers/hd/g/Gainaru:Ana) pages.
<br/>
A list of highlighted publications can be found below:


{% assign highlights = site.highlighted_publications | sort: "date" | reverse %}
{% for post in highlights %}
  {% include archive-single-highlight.html %}
{% endfor %}


