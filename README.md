# Su Xiaomu — Portfolio

One-page portfolio for **Su Xiaomu (苏小木)**, artist & game designer.
Live: **https://helin-su324.github.io/**

Built as a single static `index.html` — no build step, no dependencies, no framework.
Open the file directly in a browser and it works.

---

## Structure

Eight screens, one per scroll (snap scrolling on desktop, normal scroll on mobile):

| Screen | Content |
|---|---|
| `#top` | Hero — name, portrait, background film |
| `#p01` | ProjectAD: The Newsboy and the Smith |
| `#p02` | Dawnveil |
| `#p03` | Spore Roamer |
| `#p04` | Mushrooming Mushroom |
| `#p05` | Notes from a Serene Horizon |
| `#p06` | Other Works (4 cards, each with its own sub-page) |
| `#profile` | Profile + footer |

Each project screen has two entries:

- **DETAILS** — full-screen overlay with the original Figma pages, one image per chapter
- **PLAY DEMO** — full-screen video player (ProjectAD / Spore / Mushrooming / Notes; Dawnveil has no demo yet)

## Files

```
index.html            the whole site — markup, styles and scripts inline
.nojekyll             tell GitHub Pages to serve files as-is
images/
  figma/              50 JPGs exported from Figma (covers + detail pages)
  video/              gameplay demos, H.264 + faststart
  hero-bg.jpg/.mp4    homepage background film
  portrait-web.jpg    hero portrait
```

`ad` = ProjectAD · `dv` = Dawnveil · `sp` = Spore Roamer · `mm` = Mushrooming Mushroom · `nh` = Notes from a Serene Horizon · `ow` = Other Works
`-cover` = full-screen cover, `-01`, `-02`… = chapter images in the detail overlay.

## Editing

- **Text** — search for the sentence in `index.html` and replace it. There is exactly one copy of each line.
- **Images** — drop a replacement into `images/figma/` with the same filename. The page falls back `.jpg → .png → .webp`, and shows a placeholder instead of breaking if a file is missing.
- **Demo video** — `data-video` / `data-poster` / `data-vtitle` on the `button.pg-play` element.
- A longer Chinese walkthrough lives outside this repo (`改文字教程.md`).

## Deploy

GitHub Pages, branch `main`, root folder. Every push to `main` rebuilds the site within a minute or two.

Push over SSH (deploy key with write access is registered on this repo):

```bash
git add -A
git commit -m "update text"
git push origin main
```

## Notes

- GitHub Pages limits: site ≤ 1 GB, single file ≤ 100 MB, 100 GB bandwidth/month.
  The 10-minute Spore Roamer walkthrough is compressed to 89 MB for that reason — future long videos should be hosted on Bilibili / YouTube and embedded instead.
- Files not published (see `.gitignore`): original 3x PNG masters, unused cover art, reference spreadsheets.
