# Beacon Research Lab website

Live site: https://beacon-research-lab.github.io/beacon-research-lab/

A [Jekyll](https://jekyllrb.com) site for the Beacon Research Lab, following the lab-website template described at
[uslc-lab.github.io/aboutwebsite.html](https://uslc-lab.github.io/aboutwebsite.html) (itself adapted from [Allan Lab](https://www.allanlab.org)).
Content lives in plain-text data files, so updating the site is mostly editing YAML and Markdown.

## Updating content

Edit files directly on GitHub (pencil icon, then **Commit**). Every push to `main` rebuilds and redeploys the site
through GitHub Actions (`.github/workflows/pages.yml`) in about a minute.

| To change… | Edit |
|---|---|
| Lab name, tagline, email, address, department | `_config.yml` |
| News (newest first) | `_data/news.yml` |
| People and alumni | `_data/team_members.yml`, `_data/alumni.yml`; photos in `images/team/` |
| Research themes (About page) | `_data/research_themes.yml`; images in `images/research/` |
| Partners, funders and contracting partners (About page) | `_data/partners.yml` |
| Publications | `_bibliography/publications.bib` (BibTeX) |
| Featured publications | `_data/publist.yml` |
| Projects and funders | `_data/projects.yml`, `_pages/projects.md` |
| Page text | `_pages/*.md` |
| Logos, favicon and app icons | `images/brand/` (lockup for light backgrounds, reverse lockup for dark, app icon, black mark) |
| Colors and fonts (Mona Sans) | `_sass/_variables.scss`, `css/main.scss`, `_includes/head.html` |

Placeholders are written in `[square brackets]`. Search the repo for `[` to find them.

### Publications tips
- `published = {0}` puts an entry under **Under review**.
- `tag = {theme-one}` lists it under that research theme's "Selected papers".
- `pdf`, `arxiv`, `doi`, `url`, `code`, `abstract` fields become buttons.

## Running locally

```bash
bundle install
bundle exec jekyll serve
# open http://localhost:4000/beacon-research-lab/
```

## Custom domain

To use a domain such as **www.beaconlab.com**, add it under **Settings → Pages → Custom domain**, set `url` to the domain and `baseurl: ""`. DNS needs:
- `www` → **CNAME** record pointing to `beacon-research-lab.github.io` (not an A record)
- `beaconlab.com` (apex) → **A** records `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`



## License

MIT, like the template it's based on. Bootstrap 3 is © Twitter, Inc. (MIT).

## Accessibility

The site targets **WCAG 2.2 AA**: text contrast of at least 4.5:1, links in running text are underlined, every interactive element has a visible keyboard focus ring, a "Skip to main content" link, labelled landmarks (`Utility`, `Main` navigation), `aria-current` on the active page, a logical heading order, and reduced motion for visitors who ask for it.
When you add content, give every image meaningful `alt` text (or `alt=""` if it's decorative), and avoid putting the light orange shades behind small orange text.
