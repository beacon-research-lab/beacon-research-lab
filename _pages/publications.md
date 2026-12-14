---
title: Publications
layout: page
permalink: /publications/
lead: "Papers, preprints and other outputs from the lab."
years: [2030, 2029, 2028, 2027, 2026, 2025, 2024, 2023, 2022, 2021, 2020, 2019, 2018, 2017, 2016, 2015]
---

{% assign highlights = site.data.publist | where: "highlight", 1 %}
{% if highlights.size > 0 %}
## Highlights
<div class="highlight-grid">
{% for p in highlights %}
<div class="highlight-card">
{% if p.image %}<img src="{{ '/images/research/' | append: p.image | relative_url }}" alt="">{% endif %}
<h3>{{ p.title }}</h3>
<p>{{ p.description }}</p>
<p class="meta"><em>{{ p.authors }}</em></p>
{% if p.link.url %}<a href="{{ p.link.url }}">{{ p.link.display }}</a>{% endif %}
</div>
{% endfor %}
</div>
{% endif %}

## Full list

<div class="publications">
{% capture review %}{% bibliography --query @*[published=0]* %}{% endcapture %}
{% if review contains "<li>" %}<h3 class="year">Under review</h3>{{ review }}{% endif %}

{% for y in page.years %}
{% assign year_query = "@*[year=" | append: y | append: " && published!=0]*" %}
{% capture pubs %}{% bibliography --query {{ year_query }} %}{% endcapture %}
{% if pubs contains "<li>" %}<h3 class="year">{{ y }}</h3>{{ pubs }}{% endif %}
{% endfor %}
</div>
