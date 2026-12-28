# syedjawadakhtar.github.io

Personal site of Syed Jawad Akhtar. Plain Jekyll, built by GitHub Pages itself: no Actions, no npm, no theme gem.

## Updating content

**Step-by-step guide with copy-paste templates: [UPDATING.md](UPDATING.md).**

Everything on the page comes from YAML files in [`_data/`](_data/). Edit one, commit, push; GitHub Pages rebuilds in about a minute. You can do this from the GitHub web editor.

| To change…                         | Edit                          |
|------------------------------------|-------------------------------|
| Name, bio, "Now", links, skills    | `_data/profile.yml`           |
| Companies you founded              | `_data/experience.yml` (role with `kind: venture`) |
| Research / engineering projects    | `_data/projects.yml`          |
| Papers, theses, patents            | `_data/publications.yml`      |
| Talks and pitches                  | `_data/talks.yml`             |
| Jobs                               | `_data/experience.yml`        |
| Degrees                            | `_data/education.yml`         |
| Awards                             | `_data/awards.yml`            |
| Certifications, coursework         | `_data/courses.yml`           |
| Volunteering, memberships          | `_data/service.yml`           |

Lists are newest first. Copy an existing entry and change it. Quote any value that contains a colon (`venue: "Journal: Subtitle"`).

To add a photo, save a square image as `assets/img/profile.jpg` and set `photo: /assets/img/profile.jpg` in `profile.yml`.
To link a CV, add `cv.pdf` to the repo root and set `cv: /cv.pdf`.

## Local preview (optional)

With Ruby: `bundle install && bundle exec jekyll serve`, then open http://localhost:4000.

With Podman/Docker, no Ruby needed:

```sh
podman run --rm -p 4000:4000 -v "$PWD:/srv/jekyll" -w /srv/jekyll ruby:3.3 \
  bash -c "gem install github-pages webrick --no-document && jekyll serve -H 0.0.0.0"
```

## Deploying

Repository `syedjawadakhtar/syedjawadakhtar.github.io` → Settings → Pages → Source: *Deploy from a branch*, branch `master` (or `main`), folder `/ (root)`.

See [CONTEXT.md](CONTEXT.md) for design decisions and notes for future maintainers and AI agents.
