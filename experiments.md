---
layout: page
title: Experiments
permalink: /experiments/
description: Implementations, benchmarks, and technical investigations.
---
<div class="page-intro"><p class="eyebrow">03 / PRACTICE</p><h1>Experiments</h1><p>Small investigations and practical work: implementations, benchmarks, and lessons learned from building.</p></div>
{% assign posts = site.posts | where: "category", "Experiments" %}
<div class="article-list">{% for post in posts %}<a class="article-row" href="{{ post.url | relative_url }}"><div class="article-meta"><span>{{ post.category }}</span><span>{{ post.date | date: "%b %d, %Y" }}</span></div><div><h3>{{ post.title }}</h3><p>{{ post.description }}</p></div><span class="row-arrow">↗</span></a>{% endfor %}</div>
