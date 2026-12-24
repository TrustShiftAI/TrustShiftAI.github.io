---
layout: single
permalink: /
title: "TrustShift AI Blog"
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<p style="text-align:center;">
  <img src="/images/signalovernoise.png" alt="Signal Over Noise" style="width:100%; max-width:640px; height:auto;">
</p>

<p style="text-align:center; font-size:1.2em;"><strong>The fundamentals hold. What the frameworks miss, experience teaches.</strong></p>

## Topics

- [Executive Leadership](/leadership/)
- [Artificial Intelligence](/artificial-intelligence/)
- [Automation and Transformation](/automation-transformation/)
- [Project and Program Management](/project-program-management/)
- [Risk and Compliance](/risk-compliance/)
- [Policy](/policy/)
- [Strategic Communication](/strategic-communication/)

## Latest articles

<ul>
{% for post in site.posts limit:8 %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>

[View all articles](/year-archive/)
