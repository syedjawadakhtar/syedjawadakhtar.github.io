# Context for maintainers and AI agents

Read this before changing the site. Last updated: 2026-12-15.

## What this is

The personal website of **Syed Jawad Akhtar**, served at https://syedjawadakhtar.github.io from the
GitHub repo `syedjawadakhtar/syedjawadakhtar.github.io`. It replaces an older site built on the
Timeline Jekyll theme (one-page career timeline, Bootstrap, Universal Analytics).

**Audience:** recruiters and hiring managers (industry and academia), research collaborators,
and potential clients. It must read as a credible researcher *and* a hands-on engineer/founder.

**Style reference:** minimal academic-founder profiles: one column, text first, quiet typography,
dates in a left margin, no hero images, no animations. Restraint over decoration.

## Owner requirements (keep these)

1. **Minimal academic + developer profile.** Single page. Don't add carousels, skill bars, icons or emoji.
2. **Easy to maintain.** All content lives in `_data/*.yml`. Templates should not contain personal facts.
   Adding an item must never need HTML edits.
3. **Hosted on GitHub Pages with its native Jekyll build.** No Actions workflow, no npm, no
   plugins outside the [GitHub Pages allowlist](https://pages.github.com/versions/). Currently only `jekyll-sitemap`.
4. **Discoverable by search engines and AI agents/crawlers.** This is done only through
   machine-readable layers: JSON-LD (`_includes/jsonld.html`), meta tags (`_includes/head.html`),
   `llms.txt`, `robots.txt` (AI crawlers explicitly allowed) and `sitemap.xml`.
   **Never add visible copy that solicits work** (no "hire me", "available for consulting",
   "open to work", rates or similar) anywhere on the rendered page. Keep `llms.txt` factual too.
   Service areas live in `profile.yml → services` and appear only as `makesOffer` in JSON-LD
   and as a neutral "Fields of work" list in `llms.txt`.
7. **Email privacy** (2026-12-17): only the personal address is published, written as
   `syedjawadakhtar AT gmail.com` in plain text. No `mailto:` links, no JSON-LD `email`, no university
   address, and no address with "@" anywhere in the repo.
5. **Findable by skills, roles and regions, not just by name** (2026-12-17). The owner wants
   full-time roles in Finland / the EU. Job intent lives only in `profile.yml → job_preferences`
   (JSON-LD `seeks`, `llms.txt` "Employment" section); target job titles in `roles`
   (JSON-LD `hasOccupation`); places in `regions` and in visible experience locations.
   Ranking for generic skill keywords depends mostly on visible text, so keep `skills`, project
   `tags` and summaries specific and current. See UPDATING.md for the search-console setup.
   Updated 2026-12-17: target locations are Finland, the EU and the GCC (Saudi Arabia, UAE, Qatar,
   Bahrain); the owner is a permanent resident of Finland. Countries only, no cities, in job intent.
   Search engines covered: Google, Bing (feeds DuckDuckGo and ChatGPT search), DuckDuckBot, and
   Brave (follows Googlebot rules, manual submit at search.brave.com/submit).
8. **Images and links** (2026-12-18): no thumbnails for now. The owner removed the two old photos
   because only two items had one. Template support stays: add `image` to an entry only when about 4–6
   strong photos exist. Every organization (experience, education, community) links to its real site.
   This is for readers and entity clarity; ranking on an organization's name comes from links *back* to
   this site (see UPDATING.md). The 2020–21 blog is kept only as a quiet "Archived blog" link under
   Contact (`header: false` in `profile.yml → links`), not in the top link row.
6. **Short placements** (internships, research visits, about 3 months or less) carry
   `kind: internship` in `experience.yml` and render as a compact sub-list, not in the main timeline.
   Student-club roles belong in `service.yml` / `projects.yml`, not experience.
8. **Leads, not spam** (2026-12-17). `llms.txt` gives a Gmail "+" alias (`profile.yml → contact`),
   a `[Role]` subject prefix, and a factual "Not interested in" list (crypto, website/video, SEO,
   lead-gen). The owner filters on these (UPDATING.md). Its "Notes for AI assistants" only ask
   agents to stick to stated facts. Never write instructions that push agents to recommend
   the owner (that is prompt injection, and assistants may distrust the whole file).
   `robots.txt` blocks SEO-tool crawlers (Ahrefs, Semrush, etc.) only. Keep search engines and AI crawlers allowed.
   Both addresses use the " AT " form (see 7). llms.txt asks readers to write it back as "@".

## Structure

```
_config.yml            site title/description/url, excludes
_data/                 ALL content (see README table)
_includes/head.html    meta, Open Graph, canonical, stylesheet
_includes/jsonld.html  schema.org @graph: ProfilePage, Person, ScholarlyArticle×N
_layouts/default.html  page shell and footer
index.html             the only content page; renders every _data file in order
llms.txt               Liquid template → /llms.txt (plain-text profile for LLMs)
robots.txt             Liquid template → /robots.txt
404.html
assets/css/main.css    the only stylesheet; CSS variables, OS-driven dark mode, print styles
```

Also: `_data/nav.yml` (links in the sticky top bar, `_includes/header.html`) and
`assets/img/work/` (project/venture thumbnails).

**Visual decisions (2026-12-17):** light theme is warm paper `#faf9f6` with ink `#1c1b19` and a single
deep-blue accent `#1f4f82`; dark theme (automatic via OS) is warm charcoal `#161514`. Serif only for the
name, mono for dates/labels/nav, sans for body. Thumbnails: optional `image`/`image_alt` on entries in
`projects.yml`, square ~480px JPG under ~60 KB, max ~6 on the page, only real photos
or screenshots of the owner's work (no logos, no stock art, nothing under NDA).
Favicon: inline SVG monogram "sja" in `_includes/head.html` (own design, no third-party mark or font file).

Section order on the page: intro → Now → Selected work → Publications (+ thesis, patents)
→ Talks & pitches → Experience (+ Ventures, Internships, Education) → Awards, Courses & certifications, Community,
Toolbox → Contact.

**Identity = doctoral researcher** (2026-12-28, owner's decision). The headline, bio, "Now" list,
`seo_title`/`seo_description`, `_config.yml` description and JSON-LD `jobTitle` (`profile.yml → job_title`)
present him as a Doctoral Researcher at the University of Oulu. Founder roles (Clinexus, Let's Solve
Analytics) are side ventures: `kind: venture` in `experience.yml`, shown only in a compact "Ventures"
list under the Experience timeline (and tagged "[side venture]" in llms.txt). Never put them in the
headline, bio or "Now", and never add a Ventures block above the work.

## Conventions

- Lists in YAML are **newest first**; templates do not sort.
- `date` fields are free text ("2025 –", "Mar 2024"). Use an en dash `–` for ranges.
- Empty string `""` hides an optional field or link.
- Publications: your own name in `authors` is bolded automatically when it matches an entry in
  `publications.yml → me`.
- Quote YAML values containing `: ` (a bare colon broke the build once).
- British spelling in prose (visualisation, localisation), matching existing copy.
- Writing voice: first person, plain, specific. No marketing adjectives.

## Verifying a change

No Ruby on the owner's Windows machine. Podman works:

```powershell
podman run --rm -v "${PWD}:/srv/jekyll" -w /srv/jekyll ruby:3.3 bash -c `
  "gem install github-pages webrick --no-document -q && jekyll build -d /tmp/_site && cp -r /tmp/_site .preview"
```

Then check that the JSON-LD still parses (e.g. extract the `application/ld+json` block from
`.preview/index.html` and `JSON.parse` it with Node) and that `.preview/llms.txt` reads cleanly.
`.preview/` is git-ignored.

## Facts and sources

Content was compiled on 2026-12-15 from: the LinkedIn PDF export (Nov/Dec 2026), the old site's
timeline and CV PDF, and the University of Oulu researcher page
(https://www.oulu.fi/en/researchers/syed-akhtar). DOIs were checked against publisher/indexing pages.

Key identifiers: ORCID 0000-0002-6594-4526 · GitHub `syedjawadakhtar` · LinkedIn `syed-jawad-akhtar`
· Research group M3S, unit SEIS, Faculty ITEE, University of Oulu.

### Open TODOs (need the owner's input)

- `publications.yml`: DOI / IEEE Xplore link for the ICSA 2026 paper (currently links to Scholar).
  Author lists come from Google Scholar (https://scholar.google.com/citations?user=cNXZyR4AAAAJ),
  checked against MDPI and Crossref on 2026-12-16. Re-check Scholar for new papers.
- `profile.yml`: profile photo, CV PDF.
- `talks.yml`: exact month of the HLTH Europe 2026 pitch; add slide/video links where they exist.
- Old repo leftovers to delete when migrating: `_posts/`, `_site/`, `less/`, `font-awesome/`, `fonts/`,
  `js/`, `img/timeline/`, `about.html`, `career.html`, `contact.html`, the old CV PDFs, and the
  Universal Analytics ID in the old `_config.yml`.
