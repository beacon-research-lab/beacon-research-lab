---
title: About
layout: page
permalink: /about/
lead: "Applied research on the systems that keep young people safe and well."
banner_photo: oregon_treeline
---

{% assign partner_count = site.data.partners | where: "type", "partner" | size %}
{% assign funder_count = site.data.partners | where: "type", "funder" | size %}
<nav class="on-this-page" aria-label="On this page">
  <span class="overline">On this page</span>
  <ul>
    <li><a href="#research">Our research</a></li>
    {% if partner_count > 0 %}<li><a href="#partners">Partners</a></li>{% endif %}
    {% if funder_count > 0 %}<li><a href="#funders">Funders and contracting partners</a></li>{% endif %}
  </ul>
</nav>

<h2 id="research">Our research</h2>

We pair large state administrative and epidemiological datasets with close partnerships in schools, health systems and state agencies. The result is research designed from the start to inform decisions.

{% for theme in site.data.research_themes %}
<section class="theme-card" id="{{ theme.key }}" aria-labelledby="{{ theme.key }}-title">
{% if theme.image %}<img src="{{ '/images/research/' | append: theme.image | relative_url }}" alt="" class="theme-img">{% endif %}
<div>
<span class="focus-num big" aria-hidden="true">{{ theme.number }}</span>
<h3 id="{{ theme.key }}-title">{{ theme.title }}</h3>
{{ theme.description | markdownify }}
{% if theme.members %}<p class="meta">Team: {{ theme.members }}</p>{% endif %}
{% assign theme_query = "@*[tag=" | append: theme.key | append: "]*" %}
<a class="pub-btn" data-toggle="collapse" href="#{{ theme.key }}-papers" role="button" aria-expanded="false" aria-controls="{{ theme.key }}-papers">Selected papers<span class="sr-only"> on {{ theme.title | downcase }}</span></a>
<div class="collapse" id="{{ theme.key }}-papers">
<div class="publications">{% bibliography --query {{ theme_query }} %}</div>
</div>
</div>
</section>
{% endfor %}

{% if partner_count > 0 %}
<section class="org-section" aria-labelledby="partners">
<h2 id="partners">Partners</h2>
<p class="section-intro">We design and carry out our research with schools and community organizations, so that findings reach the people who can act on them.</p>
{% include org-list.html type="partner" %}
</section>
{% endif %}

{% if funder_count > 0 %}
<section class="org-section" aria-labelledby="funders">
<h2 id="funders">Funders and contracting partners</h2>
<p class="section-intro">Our work is supported by grants and contracts from federal and state agencies and the University of Oregon.</p>
{% include org-list.html type="funder" %}
</section>
{% endif %}
