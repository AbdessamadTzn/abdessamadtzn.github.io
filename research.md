---
layout: page
title: AI Research & Machine Learning
permalink: /research/
description: Foundations and explorations in machine learning.
---
{% assign posts = site.posts | where: "category", "Research" %}
{% if posts.size > 0 %}{% include post-list.html posts=posts %}{% else %}<p>Nothing here yet.</p>{% endif %}
