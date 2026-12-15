---
title: Team
layout: page
permalink: /team/
lead: "The people behind the Beacon Research Lab."
banner_photo: school_building
---

<div class="callout">
  We are looking for new group members. <a href="{{ '/openings/' | relative_url }}">See openings &rarr;</a>
</div>

{% assign groups = "Principal Investigator,Staff,Research Assistants,Collaborators" | split: "," %}
{% for group in groups %}
{% assign people = site.data.team_members | where: "group", group %}
{% if people.size > 0 %}
<h2>{{ group }}</h2>
<div class="team-grid">
{% for member in people %}
<div class="member-card{% if group == "Principal Investigator" %} featured{% endif %}">
<img src="{{ '/images/team/' | append: member.photo | relative_url }}" alt="Photo of {{ member.name }}" class="member-photo">
<div>
<h3>{{ member.name }}</h3>
<p class="member-role">{{ member.role | default: member.title }}</p>
{% if member.bio %}<p class="member-bio">{{ member.bio }}</p>{% endif %}
<p class="member-links">
{% if member.email %}<a href="mailto:{{ member.email }}">{% include icon.html name="mail" %}Email</a>{% endif %}
{% if member.website %}<a href="{{ member.website }}">{% include icon.html name="globe" %}Website</a>{% endif %}
{% if member.scholar %}<a href="{{ member.scholar }}">{% include icon.html name="mortar-board" %}Scholar</a>{% endif %}
{% if member.orcid %}<a href="https://orcid.org/{{ member.orcid }}">{% include icon.html name="link-external" %}ORCID</a>{% endif %}
</p>
</div>
</div>
{% endfor %}
</div>
{% endif %}
{% endfor %}

{% if site.data.alumni.size > 0 %}
<h2>Alumni</h2>
<table class="table alumni-table">
<thead><tr><th>Name</th><th>Role in the lab</th><th>Years</th><th>Now</th></tr></thead>
<tbody>
{% for a in site.data.alumni %}
<tr><td>{{ a.name }}</td><td>{{ a.role }}</td><td>{{ a.years }}</td><td>{{ a.now }}</td></tr>
{% endfor %}
</tbody>
</table>
{% endif %}
