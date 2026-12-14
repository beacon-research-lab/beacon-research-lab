---
title: Research
layout: page
permalink: /research/
lead: "[A one-sentence summary of the lab's research program.]"
---

[A paragraph describing the lab's overall research vision and approach. What questions drive the lab? Which methods do you use? Who are your partners?]

{% for theme in site.data.research_themes %}
<section class="theme-card" id="{{ theme.key }}">
{% if theme.image %}<img src="{{ '/images/research/' | append: theme.image | relative_url }}" alt="" class="theme-img">{% endif %}
<div>
<h2>{{ theme.title }}</h2>
{{ theme.description | markdownify }}
{% if theme.members %}<p class="meta">Team: {{ theme.members }}</p>{% endif %}
{% assign theme_query = "@*[tag=" | append: theme.key | append: "]*" %}
<a class="pub-btn" data-toggle="collapse" href="#{{ theme.key }}-papers" role="button">Selected papers</a>
<div class="collapse" id="{{ theme.key }}-papers">
<div class="publications">{% bibliography --query {{ theme_query }} %}</div>
</div>
</div>
</section>
{% endfor %}
