---
title: Projects & Funding
layout: page
permalink: /projects/
lead: "Funded projects and the organizations that support our work."
---

We are grateful to the following organizations for supporting our research:

- [National Institute of Mental Health (NIMH)](https://www.nimh.nih.gov)
- [Centers for Disease Control and Prevention, National Center for Injury Prevention and Control](https://www.cdc.gov/injury/)
- [Substance Abuse and Mental Health Services Administration (SAMHSA)](https://www.samhsa.gov)
- [Centers for Medicare & Medicaid Services](https://www.cms.gov), through the [Oregon Health Authority's Rural Health Transformation Program](https://www.oregon.gov/oha/HPA/HP/Pages/rural-health-transformation.aspx)
- [ACCESS Center, Prevention Science Institute, University of Oregon](https://psiaccesscenter.uoregon.edu/pilot-projects/)

{% assign ongoing = site.data.projects | where: "ongoing", 1 %}
{% assign past = site.data.projects | where: "ongoing", 0 %}

## Ongoing projects
{% for project in ongoing %}
<div class="project-card">
<h3>{{ project.title }} <span class="period">{{ project.period }}</span></h3>
<p class="meta"><strong>Funder:</strong> {{ project.funder }} &middot; <strong>Lead:</strong> {{ project.lead }}{% if project.members %} &middot; <strong>Team:</strong> {{ project.members }}{% endif %}</p>
{{ project.summary | markdownify }}
</div>
{% endfor %}

{% if past.size > 0 %}
## Past projects
{% for project in past %}
<div class="project-card past">
<h3>{{ project.title }} <span class="period">{{ project.period }}</span></h3>
<p class="meta"><strong>Funder:</strong> {{ project.funder }} &middot; <strong>Lead:</strong> {{ project.lead }}</p>
{{ project.summary | markdownify }}
</div>
{% endfor %}
{% endif %}
