---
title: Projects & Funding
layout: page
permalink: /projects/
lead: "Funded projects and the organizations that support our work."
banner_photo: mountain_town
---

## Funders

Our work is supported by:

- [National Institute of Mental Health (NIMH)](https://www.nimh.nih.gov)
- [Centers for Disease Control and Prevention, National Center for Injury Prevention and Control](https://www.cdc.gov/injury/)
- [Substance Abuse and Mental Health Services Administration (SAMHSA)](https://www.samhsa.gov)
- [Centers for Medicare & Medicaid Services](https://www.cms.gov), through the [Oregon Health Authority's Rural Health Transformation Program](https://www.oregon.gov/oha/HPA/HP/Pages/rural-health-transformation.aspx)
- [ACCESS Center, Prevention Science Institute, University of Oregon](https://psiaccesscenter.uoregon.edu/pilot-projects/)

{% assign ongoing = site.data.projects | where: "ongoing", 1 %}
{% assign past = site.data.projects | where: "ongoing", 0 %}

## Active projects
<div class="project-list" markdown="0">
{% for project in ongoing %}
<article class="project-card" id="project-{{ forloop.index }}">
<div class="project-side">
<span class="status-pill">Active</span>
<span class="project-period">{{ project.period }}</span>
</div>
<div class="project-main">
<span class="work-kicker">{{ project.kicker }}</span>
<h3>{{ project.title }}</h3>
<dl class="project-facts">
<dt>Funder</dt><dd>{{ project.funder }}</dd>
<dt>Lead</dt><dd>{{ project.lead }}</dd>
{% if project.members %}<dt>Team</dt><dd>{{ project.members }}</dd>{% endif %}
</dl>
<div class="project-summary">{{ project.summary | markdownify }}</div>
</div>
</article>
{% endfor %}
</div>

{% if past.size > 0 %}
## Completed projects
<div class="project-list" markdown="0">
{% for project in past %}
<article class="project-card past">
<div class="project-side"><span class="status-pill done">Completed</span><span class="project-period">{{ project.period }}</span></div>
<div class="project-main">
<span class="work-kicker">{{ project.kicker }}</span>
<h3>{{ project.title }}</h3>
<dl class="project-facts"><dt>Funder</dt><dd>{{ project.funder }}</dd><dt>Lead</dt><dd>{{ project.lead }}</dd></dl>
<div class="project-summary">{{ project.summary | markdownify }}</div>
</div>
</article>
{% endfor %}
</div>
{% endif %}
