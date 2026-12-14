---
title: News
layout: page
permalink: /news/
lead: "What's been happening in the lab."
---

<ul class="news-list news-full">
{% for article in site.data.news %}
<li>
<span class="news-date">{{ article.date }}</span>
<div class="news-body{% if article.important %} news-important{% endif %}">{{ article.headline | markdownify }}</div>
</li>
{% endfor %}
</ul>
