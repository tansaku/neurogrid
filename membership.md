---
layout: default
title: Membership
description: Recurring membership for the Neurogrid online community — coming soon.
permalink: /membership/
---

# Membership

<p class="page-lede">The community currently runs via <strong>Slack</strong> and <strong>Zoom round tables</strong>. We’re adding a simple recurring membership so access and scheduling stay sustainable.</p>

<h2>Status</h2>
<p class="placeholder-note">Checkout link not live yet. Request access via email in the meantime, or watch this page for a Stripe / Lemon Squeezy link.</p>

<p class="cta-row">
  {% if site.membership_url != "" %}
  <a class="btn" href="{{ site.membership_url }}">Subscribe</a>
  {% else %}
  <a class="btn" href="mailto:{{ site.contact_email }}?subject=Neurogrid%20membership%20interest">Register interest</a>
  {% endif %}
  <a class="btn btn-secondary" href="{{ '/community/' | relative_url }}">About the community</a>
</p>

<h2>What membership will cover</h2>
<ul class="bullet-list">
  <li>Access to the Slack workspace and round-table calendar</li>
  <li>Facilitated sessions and async discussion between meetups</li>
  <li>Self-serve manage / cancel via the payment provider’s portal (planned)</li>
</ul>

<p class="back-link"><a href="{{ '/' | relative_url }}">← Home</a></p>
