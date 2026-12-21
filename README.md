# LUNA MUNG & Cozy Books — Link Hub

Official one-page link hub for **Luna Mung & Friends** (public GitHub Pages site).

**Live:** https://yubjunghie.github.io/lunamung-hub/

## What's on the page

| Button | Destination |
|---|---|
| 🎁 Free 3-Page Brain Play Sample (PDF Download) | [`assets/LunaMung_Free_Sample_3p.pdf`](assets/LunaMung_Free_Sample_3p.pdf) — direct download (2.1 MB, A4) |
| 📚 Luna Mung & Friends Brain Play Workbook Vol. 1 ($10.99) | https://www.amazon.com/dp/B0HWDXPMQD |
| 🎨 Cozy Coloring Books Series ($9.99) | Vol. 1 [B0HVN5GD7W](https://www.amazon.com/dp/B0HVN5GD7W) · Vol. 2 [B0HVWDG3RN](https://www.amazon.com/dp/B0HVWDG3RN) · Vol. 3 [B0HVMNB8C5](https://www.amazon.com/dp/B0HVMNB8C5) |
| 🎁 무료 추억 타임캡슐 부록 — 부모와 함께 추억 타임캡슐 (가족용 KR / EN) | [`assets/Together_Time_Parent_Child_Time_Capsule_KR.pdf`](assets/Together_Time_Parent_Child_Time_Capsule_KR.pdf) · [`assets/Together_Time_Parent_Child_Time_Capsule_EN.pdf`](assets/Together_Time_Parent_Child_Time_Capsule_EN.pdf) — direct download (A4, 10 pages each, ~5.2 MB) |
| 🎁 무료 추억 타임캡슐 부록 — 우리의 매년 오늘 커플 타임캡슐 (연인용 KR / EN) | [`assets/Our_Year_Every_Year_Couples_Capsule_KR.pdf`](assets/Our_Year_Every_Year_Couples_Capsule_KR.pdf) · [`assets/Our_Year_Every_Year_Couples_Capsule_EN.pdf`](assets/Our_Year_Every_Year_Couples_Capsule_EN.pdf) — direct download (A4, 10 pages each, ~5.2 MB) |
| 🎬 YouTube Shorts | https://youtube.com/shorts/wAkS4cD9nDo |
| 📸 Instagram @lunamung.official | https://www.instagram.com/lunamung.official/ |

## Files

- `index.html` — the hub page (single file, mobile-first, no build step)
- `assets/lunamung.png` — Luna Mung character (`char_02.png` from the office-sticker set)
- `assets/LunaMung_Free_Sample_3p.pdf` — 3-page free sample (pages 3, 6, 20 of the 24-page EN workbook with a "Free Sample · Full 24-page book on Amazon: B0HWDXPMQD" banner)
- `assets/sample-preview.png` — 3-page sample preview image
- `assets/Together_Time_Parent_Child_Time_Capsule_KR.pdf` — 「부모와 함께 추억 타임캡슐」 무료 부록 한국어판 (A4, 10 pages, 5.4 MB, undated)
- `assets/Together_Time_Parent_Child_Time_Capsule_EN.pdf` — "Together Time — Parent & Child Time Capsule" English edition (A4, 10 pages, 5.2 MB, undated)
- `assets/Our_Year_Every_Year_Couples_Capsule_KR.pdf` — 「우리의 매년 오늘 커플 타임캡슐」 무료 부록 한국어판 (A4, 10 pages, 5.5 MB, undated)
- `assets/Our_Year_Every_Year_Couples_Capsule_EN.pdf` — "Our Year, Every Year — Couple Time Capsule" English edition (A4, 10 pages, 5.3 MB, undated)
- `preview.html` — helper that shows the hub inside a 390 × 844 phone frame for mobile QA (noindex)

## Free sample details

- Source: `downloads/kids-brain-kit/global/KDP_24p_EN.pdf`
- Pages: p3 Straight Lines & Waves (tracing), p6 Maze – Easy, p20 Color Luna & Nova
- Built by: `downloads/kids-brain-kit/work/build_free_sample_3p.py`
- Every page carries the banner `Free Sample · Full 24-page book on Amazon: B0HWDXPMQD`, linked to the Amazon product page.

## Free memory time capsule booklets (added 2026-12-21)

- Family: 「부모와 함께 추억 타임캡슐」 / "Together Time — Parent & Child Time Capsule" — print at home, no child photos or personal data stored on any server, open together 10 years later.
- Couple: 「우리의 매년 오늘 커플 타임캡슐」 / "Our Year, Every Year — Couple Time Capsule" — for couples and married pairs, add a new page on the same day every year.
- Sources: `downloads/kids-brain-kit/parent-child-memory/` and `downloads/kids-brain-kit/couple-memory/` (local filenames kept in each link's `download` attribute; repo filenames are ASCII-safe).
- All four are free PDFs (A4, 10 pages each) placed in `assets/`.
- **Undated (만년형) update — 2026-12-21:** all fixed years (2026 / 2027 / 2036) in the covers, letter seals, certificates and badges were replaced with blank year fields (`20__년` / `20__`), so the booklets can be used in any year. The four PDFs in `assets/` are the undated rebuilds.

## Updating

Edit `index.html` and push to `main`; GitHub Pages deploys automatically (Deploy from a branch → `main` / root).
