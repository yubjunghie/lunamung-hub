# LUNA MUNG & Cozy Books — Link Hub

Official one-page link hub for **Luna Mung & Friends** (public GitHub Pages site).

**Live:** https://yubjunghie.github.io/lunamung-hub/

## What's on the page

| Button | Destination |
|---|---|
| 🎁 Free 3-Page Brain Play Sample (PDF Download) | [`assets/LunaMung_Free_Sample_3p.pdf`](assets/LunaMung_Free_Sample_3p.pdf) — direct download (2.1 MB, A4) |
| 📚 Luna Mung & Friends Brain Play Workbook Vol. 1 ($10.99) | https://www.amazon.com/dp/B0HWDXPMQD |
| 🎨 Cozy Coloring Books Series ($9.99) | Vol. 1 [B0HVN5GD7W](https://www.amazon.com/dp/B0HVN5GD7W) · Vol. 2 [B0HVWDG3RN](https://www.amazon.com/dp/B0HVWDG3RN) · Vol. 3 [B0HVMNB8C5](https://www.amazon.com/dp/B0HVMNB8C5) |
| 🎬 YouTube Shorts | https://youtube.com/shorts/wAkS4cD9nDo |
| 📸 Instagram @lunamung.official | https://www.instagram.com/lunamung.official/ |

## Files

- `index.html` — the hub page (single file, mobile-first, no build step)
- `assets/lunamung.png` — Luna Mung character (`char_02.png` from the office-sticker set)
- `assets/LunaMung_Free_Sample_3p.pdf` — 3-page free sample (pages 3, 6, 20 of the 24-page EN workbook with a "Free Sample · Full 24-page book on Amazon: B0HWDXPMQD" banner)
- `assets/sample-preview.png` — 3-page sample preview image
- `preview.html` — helper that shows the hub inside a 390 × 844 phone frame for mobile QA (noindex)

## Free sample details

- Source: `downloads/kids-brain-kit/global/KDP_24p_EN.pdf`
- Pages: p3 Straight Lines & Waves (tracing), p6 Maze – Easy, p20 Color Luna & Nova
- Built by: `downloads/kids-brain-kit/work/build_free_sample_3p.py`
- Every page carries the banner `Free Sample · Full 24-page book on Amazon: B0HWDXPMQD`, linked to the Amazon product page.

## Updating

Edit `index.html` and push to `main`; GitHub Pages deploys automatically (Deploy from a branch → `main` / root).
