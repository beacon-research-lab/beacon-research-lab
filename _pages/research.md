---
title: Research
layout: page
permalink: /research/
lead: "Applied research on the systems that keep young people safe and well."
banner_photo: oregon_treeline
---

We pair large state administrative and epidemiological datasets with close partnerships in schools, health systems and state agencies. The result is research designed from the start to inform decisions.

{% for theme in site.data.research_themes %}
<section class="theme-card" id="{{ theme.key }}">
{% if theme.image %}<img src="{{ '/images/research/' | append: theme.image | relative_url }}" alt="" class="theme-img">{% endif %}
<div>
<span class="focus-num big">{{ theme.number }}</span>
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
