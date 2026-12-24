---
layout: archive
author_profile: true
title: "Automation & Transformation"
permalink: /automation-transformation/
---

Writing on automation, digital transformation, operating models, and scaling change.

<ul>
{% for post in site.categories['automation-transformation'] %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>
