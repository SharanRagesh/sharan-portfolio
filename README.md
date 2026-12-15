# sharan-portfolio

Test build of Sharan Ragesh's portfolio site: a single static `index.html`, hosted on GitHub Pages for review.
The production site (`sharanragesh.com`) is planned on Astro + Sanity + Vercel; the planning docs live in `docs/` locally (not committed).

## Layout

| Path | What it is |
| --- | --- |
| `index.html` | The merged test site (structure follows the redesign spec in `docs/`) |
| `docs/` | **Not committed.** Redesign spec, handoff, architecture notes, design montage |
| `_archive/` | The two earlier HTML previews this page was merged from. GitHub Pages (Jekyll) doesn't serve `_` folders |
| `private/` | **Not committed.** Source PDFs, profile, dossier with media (~5 GB), original zips |

## Run locally

```bash
python3 -m http.server 8420 --bind 127.0.0.1
```

Then open http://127.0.0.1:8420.

## Before anything goes public

- The page has `noindex` set. Remove it only for the real launch.
- Photography thumbnails load from Behance's CDN. Export originals into `assets/img/` to self-host.
- Qube project descriptions need employer approval before public release (see the review-later register in the spec in `docs/`).
- Confirm timeline dates and education wording (Light & Life, Saveetha) against the profile.
