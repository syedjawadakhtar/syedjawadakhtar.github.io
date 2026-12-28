# How to update the website

All content lives in plain text files in the `_data/` folder. You never need to touch HTML.
Every change you push to GitHub goes live at https://syedjawadakhtar.github.io in about a minute,
and it also updates the hidden search-engine data and `/llms.txt` automatically.

## Option A: edit on GitHub (no tools needed)

1. Open the repository on github.com and go into the `_data/` folder.
2. Click the file you want (see the table below), then the pencil icon ✏️.
3. Copy an existing entry, paste it at the **top** of the list (newest first) and change the text.
4. Click **Commit changes**. Check the site after 1–2 minutes.
   If it doesn't change, open the repo's **Actions** tab: a red ✗ means a typo in the file (see "Common mistakes").

## Option B: edit locally and preview first

```powershell
cd C:\Users\sakhtar21\Documents\git\syedjawadakhtar-website
podman run --rm -p 4000:4000 -v "${PWD}:/srv/jekyll" -w /srv/jekyll localhost/ghpages-jekyll jekyll serve -H 0.0.0.0 --force_polling
# open http://127.0.0.1:4000 ; it rebuilds when you save a file
git add -A; git commit -m "Add <what changed>"; git push
```

(If the `localhost/ghpages-jekyll` image is gone, use `ruby:3.3` and prefix the command with
`gem install github-pages webrick --no-document &&` inside `bash -c "..."`.)

## Option C: ask an AI agent

Open the folder in VS Code with Claude Code (or another agent) and say, for example:

> Read CONTEXT.md and UPDATING.md. Add this to my website: <paste the news, paper, talk, job…>.
> Then rebuild locally, check it, and show me the diff before committing.

## Where things go

| New information                              | File                       | Notes |
|----------------------------------------------|----------------------------|-------|
| New job or role change                       | `_data/experience.yml`     | Also update `headline`, `bio`, `now` in `profile.yml` and `affiliations` if the employer changed. |
| Internship / research visit (≤ ~3 months)    | `_data/experience.yml`     | Add `kind: internship`; it goes in the compact "Internships & research visits" list. |
| Where you want to work / residency status     | `_data/profile.yml` → `job_preferences` | `locations`, `residency`. Not shown on the page. |
| What you're working on now                   | `_data/profile.yml` → `now`| 3–5 short lines. Update every few months; fresh content helps search ranking. |
| New paper                                    | `_data/publications.yml`   | Copy the author list from Google Scholar; add the DOI without `https://doi.org/`. |
| Thesis / patent                              | `_data/publications.yml`   | `theses:` / `patents:` lists. |
| Talk, pitch, panel, poster                   | `_data/talks.yml`          | Add `links:` for slides or video. |
| Project                                      | `_data/projects.yml`       | Optional photo, see below. |
| Company you founded (side venture)           | `_data/experience.yml`     | Add it as a role (e.g. "Co-founder & CTO") with `kind: venture`; it appears in the compact "Ventures" list under Experience. Keep it out of `headline`, `bio` and `now`. |
| Award or hackathon result                    | `_data/awards.yml`         | |
| Certificate or course                        | `_data/courses.yml`        | |
| Volunteering or membership                   | `_data/service.yml`        | |
| Degree                                       | `_data/education.yml`      | |
| New skill or tool                            | `_data/profile.yml` → `skills` (shown on page) and `expertise` (search engines/agents) | |
| Job titles you want to be found for          | `_data/profile.yml` → `roles` | Not shown on the page. |
| Whether you're looking for a job             | `_data/profile.yml` → `job_preferences.open` | `true`/`false`. Not shown on the page. |
| Profile links (GitHub, Scholar, …)           | `_data/profile.yml` → `links` | Empty `""` hides a link. |
| Top menu                                     | `_data/nav.yml`            | |
| Google result title / description            | `_data/profile.yml` → `seo_title`, `seo_description` | Title ≤ 65 chars, description ≤ 160. |

### Templates to copy

```yaml
# _data/publications.yml  (under items:)
  - title: "Paper title: with a colon must be quoted"
    authors: "A. Author, S. J. Akhtar, B. Author"
    venue: "Journal or conference name, volume(issue), pages"
    year: 2027
    type: Journal          # or Conference
    doi: 10.xxxx/xxxxx     # or "" and add url: "https://..."

# _data/talks.yml
- title: Talk title
  event: Event name
  date: Mar 2027
  location: Helsinki, FI
  kind: Invited talk      # Pitch, Paper, Seminar, Panel, Keynote, Poster…
  links:
    - { label: Slides, url: "https://..." }

# _data/experience.yml
- role: Senior Robotics Engineer
  org: Company name
  url: https://company.com/
  date: 2027 –
  location: Helsinki, Finland
  summary: One line on what you own and the stack.

# _data/projects.yml
- title: Project name
  date: 2027
  org: Where / with whom
  summary: >-
    Two or three sentences: the problem, what you built, the result.
  tags: [ROS 2, Isaac Sim, Python]
  links:
    - { label: Code, url: "https://github.com/..." }
  image: /assets/img/work/project-name.jpg
  image_alt: What the photo shows
```

### Adding a photo

- Use real photos or screenshots of your own work only (no logos, stock images or anything under NDA).
- Square, about 480×480 px, JPG, under ~60 KB. Put it in `assets/img/work/`.
- Keep the whole page to about 6 thumbnails.
- Profile photo: `assets/img/profile.jpg`, then set `photo: /assets/img/profile.jpg` in `profile.yml`.
- CV: put `cv.pdf` in the repo root and set `cv: /cv.pdf`. A "CV" link appears in the menu.

## Common mistakes

- **A colon inside a value** breaks the build: wrap the value in quotes, `venue: "Proceedings: Part 2"`.
- **Indentation**: use spaces, never tabs, and line up with the entry above.
- **List items** start with `- ` (dash + space).
- Dates are free text. Use an en dash for ranges: `2025 – 2026`, open-ended: `2026 –`.

## Keeping search visibility up (after a big update)

1. Make sure new skills appear in visible text (`skills`, project `tags` or `summary`), not only in `expertise`.
   Search engines and agents weigh what is visible on the page most.
2. Update the same facts on LinkedIn, GitHub profile README, ORCID and Google Scholar. Agents cross-check sources.
3. In Google Search Console and Bing Webmaster Tools, use "Request indexing" / "Submit URL" for the home page.

## One-time setup: Gmail filters for recruiter mail

`/llms.txt` (what ChatGPT, Claude, Perplexity and others read) gives the alias `contact.email` from
`profile.yml` (`syedjawadakhtar+jobs AT gmail.com`; type "@" for " AT " in Gmail). It asks people to start the subject with `[Role]`.
Mail to the alias still arrives in your normal inbox. In Gmail → Settings → Filters → Create filter:

1. **Leads:** To the alias, Subject `[Role]` → *Never send to Spam*, *Star it*,
   *Always mark as important*, apply label `Leads`.
2. **Alias noise:** To the alias, *Doesn't have* `[Role]` → apply label
   `Leads/unsorted`, *Skip the Inbox*. Check it weekly. Real recruiters sometimes ignore the format.
3. **Known junk** (any address): Has the words
   `bitcoin OR crypto OR "promo video" OR "explainer video" OR backlinks OR "guest post" OR "SEO audit" OR "website redesign"`
   → *Delete it* (or label `Junk` first for a few weeks to check nothing real is caught).

If the alias starts getting spam, change the word after `+` in `profile.yml` (e.g. `+roles2027`),
push, and point filter 1 at the new alias.

## One-time setup for search (do once)

1. **Google Search Console** (search.google.com/search-console): add property
   `https://syedjawadakhtar.github.io/`, choose the *HTML tag* method, paste the `content` value into
   `google_site_verification` in `_config.yml`, push, verify, then submit `sitemap.xml`.
2. **Bing Webmaster Tools** (bing.com/webmasters): you can import from Google Search Console, or use the
   HTML tag with `bing_site_verification`. Submit `sitemap.xml`. Bing's index feeds ChatGPT search,
   Copilot and most of **DuckDuckGo**'s results, so this one step covers DuckDuckGo too.
3. **Brave Search** has its own index but no webmaster console. Submit the home page once at
   https://search.brave.com/submit (it can take weeks). Brave's crawler follows the Googlebot rules
   in `robots.txt`, which allow everything. Links from your other profiles help it find the site.
4. **Ask for links back.** This helps most when someone searches an organization's name plus yours.
   Ask for a link to https://syedjawadakhtar.github.io from: the clinexus.fi team page,
   letssolveanalytics.com, your University of Oulu researcher page (there's a "links" field), the M3S
   group pages, and any event pages that list you as a speaker (HLTH, UltraHack, Startup Weekend).
5. Link the site everywhere you have a profile: LinkedIn (Contact info → Website, and Featured),
   GitHub profile (website field and profile README), ORCID (Websites), Google Scholar (Homepage),
   University of Oulu researcher page, clinexus.fi team page, letssolveanalytics.com.
