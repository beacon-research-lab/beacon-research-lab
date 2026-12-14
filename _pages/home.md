---
title: Home
layout: home
permalink: /
excerpt: "The Beacon Research Lab."
---

## Our mission

[Two or three sentences on what the Beacon Research Lab studies and why it matters. For example: *We investigate [core question] so that [who benefits] can [outcome]. Our work brings together [discipline A], [discipline B] and [discipline C].*]

## What we work on

<div class="theme-grid" markdown="0">
{% for theme in site.data.research_themes limit: 3 %}
<a class="theme-tile" href="{{ '/research/' | relative_url }}#{{ theme.key }}">
<h3>{{ theme.title }}</h3>
<p>{{ theme.summary }}</p>
</a>
{% endfor %}
</div>

## Where we are

We are based in the [{{ site.lab.department }}]({{ site.lab.department_url }}) at [{{ site.lab.institution }}]({{ site.lab.institution_url }}). [A sentence on collaborators, centers or initiatives the lab belongs to.]

<div class="callout">
<strong>We are recruiting.</strong> We welcome motivated PhD students, postdocs and undergraduate researchers. <a href="{{ '/openings/' | relative_url }}">See current openings &rarr;</a>
</div>
