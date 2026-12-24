---
layout: page
title: AI Research & Machine Learning
permalink: /research/
description: Foundations and explorations in machine learning.
---
<div class="page-intro"><p class="eyebrow">01 / FOUNDATIONS</p><h1>AI Research &amp;<br>Machine Learning</h1><p>From mathematical foundations to learning algorithms: building intuition, studying methods, and reproducing ideas.</p></div>
{% assign posts = site.posts | where: "category", "Research" %}
<div class="article-list">{% for post in posts %}<a class="article-row" href="{{ post.url | relative_url }}"><div class="article-meta"><span>{{ post.category }}</span><span>{{ post.date | date: "%b %d, %Y" }}</span></div><div><h3>{{ post.title }}</h3><p>{{ post.description }}</p></div><span class="row-arrow">↗</span></a>{% endfor %}</div>
