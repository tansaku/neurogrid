---
layout: default
title: Apply to join
description: Apply to the Neurogrid community — vetted Slack access and online round tables for professional coders.
permalink: /apply/
---

# {{ site.data.community.application.headline }}

<p class="page-lede">{{ site.data.community.application.intro | strip }}</p>

{% assign app_url = site.data.community.join.application_url %}
{% if app_url != "" %}
<p class="cta-row"><a class="btn" href="{{ app_url }}">Open application form →</a></p>
{% else %}
<div class="placeholder-panel">
  <p><strong>Online application form coming soon.</strong> For now, email your application to <a href="mailto:{{ site.contact_email }}?subject=Neurogrid%20community%20application">{{ site.contact_email }}</a>.</p>
</div>
{% endif %}

<h2>What to include</h2>
<p>{{ site.data.community.application.fields_note | strip }}</p>

<ul class="bullet-list">
  <li>Name and email</li>
  <li>What you work on (role, organisation, or independent)</li>
  <li>LinkedIn or professional profile URL</li>
  <li>Why you want to join and what you’d bring to round-table discussions</li>
</ul>

<p class="cta-row">
  <a class="btn" href="mailto:{{ site.contact_email }}?subject=Neurogrid%20community%20application&amp;body=Name%3A%0ARole%20%2F%20organisation%3A%0ALinkedIn%20or%20profile%3A%0A%0AWhy%20join%20%2F%20what%20you%27d%20contribute%3A%0A">Email application</a>
  <a class="btn btn-secondary" href="{{ '/community/' | relative_url }}">About the community</a>
</p>

<p class="back-link"><a href="{{ '/' | relative_url }}">← Home</a></p>
