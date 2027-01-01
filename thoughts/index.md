---
layout: archive
title: "Thoughts"
permalink: /thoughts/
author_profile: true
thoughts_commentary: true
---

Notes and reflections on mathematics, physics, and beyond.

{% include thoughts-commentary.html heading_level=2 %}

{% assign thoughts = site.data.thoughts | sort: 'date' | reverse %}
{% for thought in thoughts %}
## [{{ thought.title }}]({{ thought.url | relative_url }})

{{ thought.title_zh }}

[中文]({{ thought.url | relative_url }}#chinese) · [English]({{ thought.url | relative_url }}#english)
{% endfor %}
