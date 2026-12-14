---
title: Contact
layout: page
permalink: /contact/
lead: "Get in touch with the Beacon Research Lab."
---

<div class="row">
<div class="col-sm-6" markdown="1">

## Address

{% for line in site.lab.address %}{{ line }}  
{% endfor %}

## Email

<a href="mailto:{{ site.email }}">{% include icon.html name="mail" %}{{ site.email }}</a>

</div>
<div class="col-sm-6" markdown="1">

## Lab director

**{{ site.lab.pi_name }}**  
{{ site.lab.department }}, {{ site.lab.institution }}

## Getting here

[Directions: nearest transit stop, parking, which entrance to use.] {% if site.lab.map_url != "#" %}[Open map]({{ site.lab.map_url }}){% endif %}

</div>
</div>
