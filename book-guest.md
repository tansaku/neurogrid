---
layout: default
title: Book a guest
description: Schedule a recording slot for the AI Leadership podcast via Calendly.
permalink: /book-guest/
---

# {{ site.data.podcast.guest.headline }}

<p class="page-lede">{{ site.data.podcast.guest.blurb | strip }}</p>

{% include calendly-embed.html %}

<h2>Before you book</h2>
<ul class="bullet-list">
  {% for item in site.data.podcast.guest.expectations %}
  <li>{{ item }}</li>
  {% endfor %}
</ul>

<p class="back-link"><a href="{{ '/podcast/' | relative_url }}">← Podcast</a> · <a href="{{ '/' | relative_url }}">Home</a></p>
