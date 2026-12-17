---
title: About this website
layout: page
permalink: /aboutwebsite/
---

This website is built with [Jekyll](https://jekyllrb.com) and [Bootstrap](https://getbootstrap.com/docs/3.4/), following the open lab-website template described at the [Secure Learning and Control Lab](https://uslc-lab.github.io/aboutwebsite.html), which was itself adapted from [Allan Lab](https://www.allanlab.org). The code is released under the MIT License.

## How to update the site

All content is plain text, so you can edit it directly on GitHub (open a file, click the pencil icon, then commit). Each commit to `main` rebuilds and republishes the site automatically within a minute or two.

| To change… | Edit |
|---|---|
| Lab name, tagline, email, address | `_config.yml` |
| News items (newest first) | `_data/news.yml` |
| People and alumni | `_data/team_members.yml`, `_data/alumni.yml` (photos go in `images/team/`) |
| Research themes | `_data/research_themes.yml` |
| Partners, funders and contracting partners | `_data/partners.yml` |
| Publication list | `_bibliography/publications.bib` (BibTeX) |
| Highlighted publications | `_data/publist.yml` |
| Projects and funding | `_data/projects.yml` and `_pages/projects.md` |
| Page text | the files in `_pages/` |
| Colors and fonts | `css/main.scss` |

YAML is strict about indentation, so copy an existing entry and change its values.
