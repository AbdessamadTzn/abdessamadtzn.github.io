---
layout: page
title: Archive
permalink: /archive/
---
<div class="page-intro"><p class="eyebrow">INDEX</p><h1>All writing</h1><p>Articles, research notes, and engineering explorations.</p></div>
<div class="article-list">{% for post in site.posts %}<a class="article-row" href="{{ post.url | relative_url }}"><div class="article-meta"><span>{{ post.category }}</span><span>{{ post.date | date: "%b %d, %Y" }}</span></div><div><h3>{{ post.title }}</h3><p>{{ post.description }}</p></div><span class="row-arrow">↗</span></a>{% endfor %}</div>
