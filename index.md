---
layout: home
title: Home
---

<div class="hero">
  <p class="eyebrow">INDEPENDENT TECHNICAL PUBLICATION</p>
  <h1>Understanding intelligence.<br><span>Engineering what comes next.</span></h1>
  <p class="hero-copy">I’m Abdessamad, a Data &amp; AI Engineer exploring the foundations of machine learning and building reliable, production-ready AI systems.</p>
  <div class="hero-links">
    <a class="button button-primary" href="{{ '/research/' | relative_url }}">Explore research</a>
    <a class="text-link" href="{{ '/engineering/' | relative_url }}">Explore AI engineering <span>→</span></a>
  </div>
</div>

<section class="topic-grid">
  <a class="topic-card" href="{{ '/research/' | relative_url }}">
    <span class="topic-index">01 / FOUNDATIONS</span>
    <h2>AI Research &amp; Machine Learning</h2>
    <p>Linear algebra, probability, optimization, statistical learning, deep learning, and paper explorations.</p>
    <span class="card-arrow">Explore topics ↗</span>
  </a>
  <a class="topic-card" href="{{ '/engineering/' | relative_url }}">
    <span class="topic-index">02 / SYSTEMS</span>
    <h2>AI Engineering</h2>
    <p>LLMs, retrieval systems, agents, tool use, evaluation, backend architecture, and infrastructure.</p>
    <span class="card-arrow">Explore topics ↗</span>
  </a>
  <a class="topic-card" href="{{ '/experiments/' | relative_url }}">
    <span class="topic-index">03 / PRACTICE</span>
    <h2>Experiments</h2>
    <p>Implementations, benchmarks, technical investigations, and lessons from building real systems.</p>
    <span class="card-arrow">Explore topics ↗</span>
  </a>
</section>

<section class="section-block">
  <div class="section-heading">
    <div><p class="eyebrow">THE NOTEBOOK</p><h2>Latest writing</h2></div>
    <a class="text-link" href="{{ '/archive/' | relative_url }}">All articles <span>→</span></a>
  </div>
  {% assign latest_posts = site.posts | sort: "date" | reverse %}
  <div class="article-list">
    {% for post in latest_posts limit: 6 %}
      <a class="article-row" href="{{ post.url | relative_url }}">
        <div class="article-meta"><span>{{ post.category | default: "Notes" }}</span><span>{{ post.date | date: "%b %d, %Y" }}</span></div>
        <div><h3>{{ post.title }}</h3><p>{{ post.description }}</p></div>
        <span class="row-arrow">↗</span>
      </a>
    {% endfor %}
  </div>
</section>

<div class="closing-note">
  <p class="eyebrow">A WORK IN PROGRESS</p>
  <p>This publication is a living notebook. Ideas are explored, implementations are tested, and conclusions are updated as the field evolves.</p>
</div>
