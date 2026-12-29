# Status

Only what the repo can't tell you. This repo is public, so nothing private goes here.

## Hosting

- Cloudflare Pages serves neiladit.com and GitHub Pages serves neiladit.github.io, both from `master`. A green GitHub build says nothing about neiladit.com.
- Cloudflare's build command must be `bundle exec jekyll build`. Plain `jekyll build` fails there.
- Keep Ruby at a version Cloudflare has ready. With 3.1.4 it compiled Ruby on every deploy, about 8.5 minutes against under 30 seconds on 3.4.4 (Dec 28, 2026).

## Side Projects page

- Goal: something easy to say out loud, "go to neiladit.com and tap Side Projects".
- Tone is nonchalant and low effort. "Projects" sounded academic.
- A plain list: icon, name, one line. Colored banners and cards were tried and rejected for looking like an advertisement.
- Teaching, Publications and Side Projects share the small underlined heading. Blog has no page heading, on purpose: it opens straight into the posts.
