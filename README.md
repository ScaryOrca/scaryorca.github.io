# ScaryOrca

Personal site built with [Zola](https://www.getzola.org/) from the 1-bit /
dithered design in `mockup/`. Requires **Zola 0.23+** (the templates use
Tera 2 components; tested with 0.23.6).

## Run it

```bash
zola serve     # live preview at http://127.0.0.1:1111
zola build     # writes the static site to public/
```

Before deploying, change `base_url` in `config.toml` from `https://example.com`
to your real domain.

## Layout

```
config.toml              Site title, base_url, home copy, feed settings
content/
  _index.md              Home page front matter (headline, lead)
  posts/_index.md        Posts section (sorted by date, page_template post.html)
  posts/*.md             One file per post
  projects/_index.md     Projects section (sorted by weight, page_template project.html)
  projects/*.md          One file per project
templates/
  base.html              Page shell: masthead, nav, footer, CSS/feed links
  index.html             Home: hero, then Projects and Posts card grids
  section.html           /posts/ and /projects/ listing pages
  post.html              Post layout
  project.html           Project layout
  components.html        Global Tera components: card(...) and dither(...)
  404.html               Not-found page
static/assets/
  style.css              All styling (copied from the mockup + Markdown rules)
  dither-orca.webp       Hero image (lossless WebP — keep dither images lossless)
mockup/                  Original hand-built mockup, not part of the build
```

## Adding a post

Create `content/posts/my-post.md`:

```toml
+++
title = "My post"
description = "One-line summary, shown on the card, page header, and in search/meta tags."
date = 2027-01-15

[extra]
kicker = "Local models"          # shown as "Posts / Local models"
tags = ["Local", "Quantization"] # extra outlined chips in the header
+++

Body text in Markdown.
```

## Adding a project

Create `content/projects/my-project.md`:

```toml
+++
title = "My Project"
description = "One-line summary shown on the card and page header."
weight = 3                       # order on the home page (1 first)

[extra]
category = "CLI"                 # chip on the home-page card
kicker = "CLI tool"              # shown as "Projects / CLI tool"
tags = ["TypeScript", "CLI", "v1.2"]

[[extra.links]]
label = "Source code"
url = "https://github.com/you/my-project"

[[extra.links]]
label = "Documentation"
url = "https://example.com/docs"
+++

Body text in Markdown.
```

Both `extra.tags` and `extra.links` are optional.

## Markdown and components

Zola 0.23 removed shortcodes and templates Markdown with Tera directly.
Components live in `templates/components.html` and are global:

- **Figures** — use the `dither` component in any post or project body:

  ```
  {{ <dither src="assets/dither-orca.webp" alt="Description" caption="fig. 01 — caption" credit="1-bit dither" /> }}
  ```

  `src` is a path under `static/`. Optional `width` / `height` default to
  520 / 347. Plain Markdown images also get the framed treatment via CSS.

- **Cards** — `index.html` and `section.html` call the `card` component, whose
  "Read" link carries a `.card-link::before` overlay that makes the whole card
  clickable. The link name includes a visually hidden copy of the title.

- **Code blocks** — syntax highlighting is intentionally left off so code stays
  monochrome. Zola emits `<pre><code data-lang="bash">`, and CSS turns
  `data-lang` into the black label strip. Don't add a `[markdown.highlighting]`
  section unless you want coloured code.

## Deploying to GitHub Pages

`zola build` produces a self-contained `public/` folder (already ignored by
git). The workflow in `.github/workflows/pages.yml` installs Zola 0.23.6,
runs `zola build`, and deploys `public/` with GitHub Pages.

1. Push to `main`.
2. Repo **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. The push (or **Actions → Deploy to GitHub Pages → Run workflow**) builds and
   deploys the site.
4. For a custom domain, set it under **Settings → Pages → Custom domain** and
   point your DNS records at GitHub Pages. With an Actions deployment no `CNAME`
   file is required.

Alternative without Actions: run `zola build` locally, publish the contents of
`public/` to a `gh-pages` branch, and deploy Pages from that branch.
