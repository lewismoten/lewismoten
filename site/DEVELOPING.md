# Developing the portfolio site

How my portfolio site is laid out and built. It lives in `site/` of my profile repository; the profile `README.md` at the root is separate (its project tables come from `projects/*.yaml` through `scripts/update-projects.sh`). The site is served at https://github.lewismoten.com/ (my own hosting; `site.json` `url` is the canonical address) and at https://lewismoten.github.io/ from the lewismoten.github.io repository (this same code, pushed there); the profile repository lewismoten keeps the README and its own Pages copy at /lewismoten/.

The site: a home page, a case study for each project, and short dated project posts that link to my blog for the long write-ups. It is plain static HTML made by one small Node script, with no framework and no dependencies.

## Layout

| Path | What it holds |
| --- | --- |
| `build.mjs` | The build script. Reads the content, writes `../docs/`. |
| `site.json` | Name, headline, intro, About text, contact links, resume links, navigation; `url` (canonical base) and `hosted` (links to projects that moved to my own domain: old URL prefix -> new URL, applied to every page at build time); `redirects` (old page path -> `{ title, to }`: the build writes a small page there that sends visitors on, so old links keep working). |
| `content/projects.json` | One entry per project, in groups. |
| `content/posts/*.md` | One short post per file. |
| `img/` | Images. `img/projects/<slug>.jpg` is the project's social preview (640 x 320, the hero and the `og:image`). `<slug>-sm.jpg` is its miniature (320 x 160) for cards. |
| `static/` | CSS, the theme and filter scripts, favicon. Copied to `../docs/` as is. |
| `../docs/` | The built site, at the repository root so GitHub Pages can serve it. Committed. Never edit it by hand. |

## Build

```sh
node build.mjs
```

Needs Node 20 or newer. Run it from `site/`. It rebuilds `../docs/` from scratch and stops with a message if a post or project is missing a required field. To look at it locally:

```sh
npx http-server ../docs -p 8150
```

(or any static server that serves `docs/` as the site root).

Or open `../docs/index.html` straight from the file system: the build writes every link between pages as a relative link ending in `index.html`, so it works without a server. The 404 page is the exception (GitHub serves it at any depth), so its links go to the live site.

## Add a project

AvioWeave repositories are not added here one by one: they live in the [avioweave organization](https://github.com/avioweave) and are listed on [avioweave.github.io](https://avioweave.github.io/) (its `repos.json`, then `python3 scripts/update.py` in that repository). This site keeps a single AvioWeave entry that links there. The old demo addresses (`/avioweave-<name>/`) forward to the new ones from `static/avioweave-*/index.html` and the 404 page.


Add an object to `content/projects.json`:

- `slug`, `title`, `subtitle`, `group` (one of the `groups` at the top), `featured` (true shows it on the home page), `pitch` (one sentence), `tags`, `alt` (the preview image's alt text).
- `links`: `demo`, `source`, and lists `video`, `press`, `other`, each `{ "label", "url" }`.
- Details page text: `problem`, `results` and `role` make the Executive summary; `built`, `hard` and the `tags` (as Stack) make the Technical overview. An optional `made` (how it was made: tools, models, methods) shows there as How it was made. Keep it 120 to 250 words in all and only say what the repository or my own pages say. A missing `hard` or `results` is skipped.
- Images: the repository's social preview, saved as `img/projects/<slug>.jpg` (640 x 320, under about 150 KB) and a miniature `img/projects/<slug>-sm.jpg` (320 x 160, under about 30 KB). On macOS: `sips -s format jpeg -s formatOptions 75 -z 160 320 in.png --out img/projects/<slug>-sm.jpg`.

Projects that belong together go in `series` at the top of `content/projects.json` (a name and the slugs in order); each of their pages shows a numbered Part of a series strip. Give a series a `page` and write `content/series/<page>.json` (title, description, intro, columns, rows, steps, notes) for its own side-by-side page at `/series/<page>/`.

Text in the case-study fields can use `**bold**`, `*italic*`, `` `code` `` and `[links](https://...)`.

## Add a post

Create `content/posts/YYYY-MM-DD-short-name.md`:

```
---
title: The post title
date: 2026-11-08
project: a-project-slug
images:
  - src: /img/projects/a-project-slug.jpg | Alt text | 640 | 320
blog: https://lewismoten.com/...   (or link: and linklabel: for another page)
---
A short paragraph or two.
```

Every image line is `path | alt text | width | height`, with an optional fifth part `pixel` for pixel art. Put screenshots in `img/posts/`. Posts are sorted newest first, appear in the feed at `/feed.xml`, and each gets its own page. Always give the post a date.

## Publish

The site is served from the `docs/` folder of the `main` branch (Settings, Pages, Deploy from a branch, `main`, `/docs`). There is no GitHub Action; I build on my Mac and commit `docs/`.

```sh
cd site
node build.mjs
git add . ../docs
git commit -m "Update site"
git push
```

## Checks I ran

Axe (WCAG 2.2 AA and best practices) at 1440 and 390 pixels wide, in light and dark, with Playwright's bundled Chromium, plus a check that no page scrolls sideways at 390 pixels.

## Credits

Project previews are each repository's own social preview. How each preview was made is noted in its own repository. The build script, styles, and first draft of the case studies were written with Claude (Claude Sonnet 5.5, Anthropic) from my repositories and pages.
