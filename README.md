# LUNA MUNG Studio — 무료 자료 허브 (5개 서랍)

Official one-page free link hub for **Luna Mung & Friends** (public GitHub Pages site).

**Live:** https://yubjunghie.github.io/lunamung-hub/

> 2026-12-26: 「첫 방문자 3초 규칙 · 5개 서랍」 개편. 기존 파일·게임·PDF·링크·서브페이지는 하나도 삭제하지 않았고, 첫 화면에 5개 서랍 바로가기 카드를 모두 노출한다(모바일 390×844 첫 화면 안에 ①~⑤ 모두 표시).
>
> 2026-12-27: **동사형 5개 서랍 이름 + 2027 신년 시즌 배너**(로컬 수정, push 대기). 서랍 순서를 마이벨(뮤즈) 허브 제안대로 게임을 ①로 올리고 이름을 동사형으로 바꿨다 — `① 친구랑 놀기 ② 일상 공감 1분 ③ 아이와 배우기 ④ 책·스티커 보기 ⑤ 추억 남기기`. 맨 위(헤더와 서랍 카드 사이)에 2027 신년 시즌 배너(만다라트·30일 펀치카드·새해 한복 에디션·추억 타임캡슐 안내)를 추가했다. 기존 앵커 id(`#minigame`·`#shorts`·`#kids`·`#books`·`#time-capsule`·`#newyear`·`#capsule-list` 등)는 순서 변경과 무관하게 그대로다.

## 5개 서랍 구조 (2026-12-27 기준)

| 서랍 | 이동 | 대상 한 줄 | 들어 있는 것 |
|---|---|---|---|
| ① 친구랑 놀기 | `#minigame` | 모임에서 바로 · 붕어빵 복불복 | 「루나멍 붕어빵 복불복」 (`./games/bungeoppang/`) · YouTube 야외 게임 1분 컷 1화(`youtube.com/shorts/m1FuMGa5lE4`) |
| ② 일상 공감 1분 | `#shorts` | 출근길·퇴근길 1분 쇼츠 | YouTube `@lunamung.studio` · Instagram `@lunamung.studio` · Facebook `LUNA MUNG Studio` · 대표 쇼츠(`youtube.com/shorts/wAkS4cD9nDo`) |
| ③ 아이와 배우기 (루나멍 키즈) | `#kids` | 유아·초등 부모님 · 무료 학습 | 무료 두뇌놀이 워크북 맛보기 3쪽 · 입체 스토리 큐브 DIY · 비밀 보물찾기 DIY · **「우리 아이 첫 순간 다이어리」 무료 베타(`kids-diary/`)** · 루나멍 두뇌놀이터 미니앱 · 「루나멍 키즈 \| LunaMung Kids」 채널 오픈 준비 중 배지 |
| ④ 책·스티커 보기 | `#books` | 선물용 책 · 이모티콘·스티커 | Amazon 작가 페이지(`amazon.com/author/dongyubcha`) · **Cozy Seoul Cafe 무료 컬러 가이드(`cozy-seoul-cafe-guide/`)** · KDP 6권(Live) · 크몽 전자책 2종(Kmong `#947473`·`#954067`) · 크몽 스토어 · 이모티콘·스티커 안내 |
| ⑤ 추억 남기기 | `#time-capsule` | 가족·연인 타임캡슐 · 2027 신년표 · 힐링 | 2027 만다라트·30일 펀치카드(`#newyear`) · 만년형 추억 타임캡슐 한·영 4종 · 호루미 미니드라마 EP1(`youtube.com/shorts/j1TtEKVdPeY`) · 허그 힐링 룸 미니앱 |

### 2026-12-27 상단 2027 신년 시즌 배너 (`#newyear-banner`)

헤더 바로 아래·서랍 카드 위에 3개 카드 배너를 배치했다(모바일 390×844 첫 화면에 배너 + 5개 서랍 카드까지 모두 보임).

| 카드 | 이동 | 비고 |
|---|---|---|
| 🎯 2027 만다라트 | `assets/lunamung_2027_mandalart_a4.pdf` | `data-sub-lock` (⑤ `#newyear` 카드와 같은 PDF) |
| 🐾 30일 펀치카드 | `assets/lunamung_2027_30day_punchcard_a4.pdf` | `data-sub-lock` (⑤ `#newyear` 카드와 같은 PDF) |
| 👘 새해 한복 에디션 | `https://www.facebook.com/lunamungstudio/` | 프로필·커버에 적용된 2027 한복 에디션 보러 가기 |
| 안내줄 | `#capsule-list` · Instagram · Facebook · Amazon 작가 페이지 | 기존 라이브 링크만 연결 |

### 바뀐 것 요약 (2026-12-27)
- 5개 서랍 **표시 이름**을 동사형으로 변경하고, 마이벨 허브 제안대로 **순서를 ① 친구랑 놀기(게임) → ② 일상 공감 1분**으로 바꿨다(앵커 id는 그대로).
- 서랍 카드 부제를 “무엇을 하는 곳인지” 한 줄로 다듬고(.dn-sub), 보조 글자 대비를 높였다(ink-faint → #8a6f5c).
- 무료 PDF 카드 3장: 화살표 `↓` 대신 **`PDF 받기 ↓`** CTA 칩, 깃발 문구 `무료 PDF · FREE` / `NEW · 무료 PDF`.
- ⑤ 새해 섹션 제목·문구는 그대로 보존, ③의 “④ 컬러링북·전자책 서랍” 안내 문구만 “④ 책·스티커 보기 서랍”으로 갱신.
- 새 자산 1개: `assets/lunamung_hanbok_profile_2027_preview.png` (360×360, 2027 한복 프로필 미리보기, 91 KB).

### 바뀐 링크 하나 (2026-12-26)
- Instagram: 구 `@lunamung.official`(인증 차단으로 사용 중단) → 브랜드 공식 **`@lunamung.studio`** 로 교체.

## 링크 목록

| 항목 | 목적지 |
|---|---|
| 🎁 두뇌놀이 워크북 맛보기 3쪽 (Free 3-Page Brain Play Sample) | [`assets/LunaMung_Free_Sample_3p.pdf`](assets/LunaMung_Free_Sample_3p.pdf) — `data-sub-lock` |
| 🎲 루나멍 & 호루미 입체 스토리 큐브 DIY (A4 2쪽 맛보기) | [`assets/LunaMung_DIY_StoryCube_Sample.pdf`](assets/LunaMung_DIY_StoryCube_Sample.pdf) — `data-sub-lock` |
| 🗺️ 루나멍 & 호루미 우리 집 비밀 보물찾기 DIY (A4 2쪽 맛보기 · 4~9세) | [`assets/LunaMung_DIY_TreasureHunt_Sample.pdf`](assets/LunaMung_DIY_TreasureHunt_Sample.pdf) — `data-sub-lock` |
| 🎯 2027 만다라트 계획표 (A4 PDF · 81칸) | [`assets/lunamung_2027_mandalart_a4.pdf`](assets/lunamung_2027_mandalart_a4.pdf) — `data-sub-lock` · preview `assets/lunamung_2027_mandalart_preview.png` |
| 🐾 2027 30일 펀치카드 (A4 PDF · 30칸) | [`assets/lunamung_2027_30day_punchcard_a4.pdf`](assets/lunamung_2027_30day_punchcard_a4.pdf) — `data-sub-lock` · preview `assets/lunamung_2027_30day_punchcard_preview.png` |
| 🎁 부모와 함께 추억 타임캡슐 (가족용 KR / EN) | [`assets/Together_Time_Parent_Child_Time_Capsule_KR.pdf`](assets/Together_Time_Parent_Child_Time_Capsule_KR.pdf) · [`assets/Together_Time_Parent_Child_Time_Capsule_EN.pdf`](assets/Together_Time_Parent_Child_Time_Capsule_EN.pdf) — `data-sub-lock` |
| 🎁 우리의 매년 오늘 커플 타임캡슐 (연인용 KR / EN) | [`assets/Our_Year_Every_Year_Couples_Capsule_KR.pdf`](assets/Our_Year_Every_Year_Couples_Capsule_KR.pdf) · [`assets/Our_Year_Every_Year_Couples_Capsule_EN.pdf`](assets/Our_Year_Every_Year_Couples_Capsule_EN.pdf) — `data-sub-lock` |
| 👘 2027 한복 에디션 미리보기 | [`assets/lunamung_hanbok_profile_2027_preview.png`](assets/lunamung_hanbok_profile_2027_preview.png) — 상단 신년 배너용 360×360 썸네일 (원본 `downloads/newyear-hanbok-2027/lunamung_hanbok_profile_2027.png`) |
| 🐟 루나멍 붕어빵 복불복 (무료 미니게임) | [`games/bungeoppang/`](games/bungeoppang/) |
| 📚 Amazon KDP 6권 / 작가 페이지 | https://www.amazon.com/author/dongyubcha · `B0HVN5GD7W` · `B0HVWDG3RN` · `B0HVMNB8C5` · `B0HX1DJH49` · `B0HWDXPMQD` · `B0HWZLB5VZ` |
| 🇰🇷 크몽 전자책 | https://kmong.com/gig/947473 (초등 영어 두뇌 퍼즐북 24쪽) · https://kmong.com/gig/954067 (초등 말랑말랑 단어 지혜 노트 50쪽) · 스토어 https://kmong.com/@루나멍스튜디오 |
| 📱 SNS | YouTube https://www.youtube.com/@lunamung.studio · Instagram https://www.instagram.com/lunamung.studio/ · Facebook https://www.facebook.com/lunamungstudio/ |
| 🎬 호루미 미니드라마 EP1 | https://youtube.com/shorts/j1TtEKVdPeY |
| 🏕️ 야외 게임 1분 컷 1화 | https://youtube.com/shorts/m1FuMGa5lE4 |
| 🎬 대표 쇼츠 (기존) | https://youtube.com/shorts/wAkS4cD9nDo |
| 🧠 루나멍 두뇌놀이터 미니앱 | `pickle://mini-app?id=d8632e08-1eb2-4c4d-9e99-9954a43ef5c0` (Pickle 앱에서 열림) |
| 📔 우리 아이 첫 순간 다이어리 (무료 베타) | [`kids-diary/`](kids-diary/) — https://yubjunghie.github.io/lunamung-hub/kids-diary/ |
| 🎨 Cozy Seoul Cafe 무료 컬러 가이드 | [`cozy-seoul-cafe-guide/`](cozy-seoul-cafe-guide/) — https://yubjunghie.github.io/lunamung-hub/cozy-seoul-cafe-guide/ |
| 💬 다이어리 의견 · 아이디어 (Google Form) | https://docs.google.com/forms/d/e/1FAIpQLSfHmAB_UKsXDNTEg3sgzkPZmTmi1-NMTua-5xET4pYLGdq1sQ/viewform (formId `1TppEAPhjx3qyECPuillijBVtqHauQHmTtBWx9eAg4u8`) |
| 🫂 허그 힐링 룸 미니앱 | `pickle://mini-app?id=dabfbbdd-ef51-4769-9a12-9a04db1a0b0d` (Pickle 앱에서 열림) |

## Files

- `index.html` — the hub page (single file, mobile-first, no build step). 2026-12-26 5-drawer layout; Korean web fonts Jua(제목) + Noto Sans KR(본문) added to Google Fonts link.
- `assets/lunamung.png` — Luna Mung character (`char_02.png` from the office-sticker set)
- `assets/LunaMung_Free_Sample_3p.pdf` — 3-page free sample (pages 3, 6, 20 of the 24-page EN workbook with a "Free Sample · Full 24-page book on Amazon: B0HWDXPMQD" banner)
- `assets/LunaMung_DIY_TreasureHunt_Sample.pdf` — 「🗺️ 루나멍 & 호루미 우리 집 비밀 보물찾기 DIY」 A4 2-page sample (page 1, ages 4–6: 4 picture clue cards + mission card, badges and family coupon; page 2, ages 7–9: DIY A–Z cipher wheel + 2 encrypted riddle clue cards, parent coaching). Source: `downloads/kids-brain-kit/diy-treasure-hunt/루나멍_비밀_보물찾기_DIY_맛보기.pdf` (local Korean filename is kept in the link's `download` attribute; repo filename is ASCII-safe).
- `assets/LunaMung_DIY_StoryCube_Sample.pdf` — 「🎲 루나멍 & 호루미 입체 스토리 큐브 DIY」 A4 2-page sample (page 1: character cube net; page 2: place/mission cube net + play guide). Source: `downloads/kids-brain-kit/diy-story-cube/루나멍_입체_스토리큐브_DIY_맛보기.pdf`.
- `assets/lunamung_2027_mandalart_a4.pdf` — 「2027 만다라트 계획표」 무료 양식 A4 1장 (9×9 = 81칸 · 벡터 PDF). Source: `downloads/newyear-2027-mandalart/LUNA_MUNG_2027_만다라트_계획표_A4.pdf`.
- `assets/lunamung_2027_mandalart_preview.png` — web-optimized thumbnail (640×905, palette PNG, ~30 KB) of the mandalart planner.
- `assets/lunamung_2027_30day_punchcard_a4.pdf` — 「2027 30일 펀치카드」 무료 양식 A4 1장 (30개 발바닥 도장 칸 · 벡터 PDF). Source: `downloads/newyear-2027-mandalart/LUNA_MUNG_2027_30일_펀치카드_A4.pdf`.
- `assets/lunamung_2027_30day_punchcard_preview.png` — web-optimized thumbnail (640×905, palette PNG, ~55 KB) of the punch card.
- `assets/sample-preview.png` — 3-page sample preview image (기존 파일 보존)
- `assets/Together_Time_Parent_Child_Time_Capsule_KR.pdf` — 「부모와 함께 추억 타임캡슐」 무료 부록 한국어판 (A4, 10 pages, undated)
- `assets/Together_Time_Parent_Child_Time_Capsule_EN.pdf` — "Together Time — Parent & Child Time Capsule" English edition (A4, 10 pages, undated)
- `assets/Our_Year_Every_Year_Couples_Capsule_KR.pdf` — 「우리의 매년 오늘 커플 타임캡슐」 무료 부록 한국어판 (A4, 10 pages, undated)
- `assets/Our_Year_Every_Year_Couples_Capsule_EN.pdf` — "Our Year, Every Year — Couple Time Capsule" English edition (A4, 10 pages, undated)
- `games/bungeoppang/` — 「루나멍 붕어빵 복불복」 무료 미니게임 (2~8명 · 잠금 없음, v1.0 live). Back link `../../` → hub.
- `kids-diary/index.html` — 「우리 아이 첫 순간 다이어리」 무료 베타 웹앱 (2026-12-28 배포). Source copy: `work/kids-first-moments/index.html` (Pickle 미니앱 원본은 그대로 보존). 0원 · 서버 없음: 데이터는 보는 사람의 브라우저 `localStorage`(`kfm.child`, `kfm.moment.*`, `kfm.seed`, `kfm.schema_version=1`)에만 저장. 「내 기록 지키기」 접이식 섹션에서 `.json` 백업 저장·불러오기(같은 id는 합치고 다른 기록은 보존, 모르는 키·상위 `schema_version`은 건드리지 않음), 「의견 · 아이디어 남기기」 Google Form 링크, 무료 베타·미리보기 영상 안내를 포함. 3걸음 UX·오트밀 리넨 팔레트 유지, 공개 웹용으로 Google Fonts(Hahmlet·Jua·Gaegu·Noto Sans KR)만 추가(JS·쿠키·광고·추적 없음).
- `cozy-seoul-cafe-guide/index.html` — 『Cozy Seoul Cafe』(KDP 6탄, ASIN `B0HX1DJH49`, 70쪽) 무료 컬러 레퍼런스 가이드 (2026-12-28 추가). 영문 메인 + 짧은 한글 안내: 추천 팔레트 6세트(각 5색, HEX 코드 탭 복사) · 색연필·마커·수성펜 초보자 팁과 3단계 그라데이션 · 14-Day Cafe Lessons 맛보기 5개(Day 1·2·3·13·14, 책 쪽수 표기) · Amazon 바로가기 `https://www.amazon.com/dp/B0HX1DJH49` · 이 페이지 URL의 QR 코드. 팔레트는 책 표지에서 추출한 색과 실제 수록 장면(NO.01~NO.40)·단어(한옥·벚꽃·딸기·말차·달·한복 등)에 맞췄고, 문의·쪽수는 70쪽 페이퍼백 판형의 인쇄 쪽수. 광고·쿠키·추적·개인정보 수집 0(클릭 시 클립보드 복사만, 저장 없음). QR 원본·카드 PNG·SVG: `downloads/kdp-color-guide/`.
- `cozy-seoul-cafe-guide/assets/` — `cozy-seoul-cafe-cover.jpg`(표지, 620px) · `cozy-seoul-cafe-guide-qr.png`(1080×1080) · `cozy-seoul-cafe-guide-qr.svg`(벡터).
- `preview.html` — helper that shows the hub inside a 390 × 844 phone frame for mobile QA (noindex)

## Sub2Unlock — subscriber free unlock (added 2026-12-21, unchanged in 5-drawer layout)

All eleven free PDF links (3-page sample, treasure hunt DIY sample, story cube DIY sample, 2 new-year printables in ⑤, 4 time-capsule booklets, plus the 2 new-year printables duplicated in the top 2027 banner) carry `data-sub-lock`. Until unlocked, clicking one opens the 「🔔 구독자 무료 잠금 해제」 modal instead of the PDF:

- **Step 1** — `🔔 루나멍 스튜디오 구독하러 가기 (Subscribe on YouTube)` opens `https://www.youtube.com/@lunamung.studio?sub_confirmation=1` in a new tab.
- After Step 1 is clicked, a **4-second countdown** runs and then **Step 2** (`✅ 구독 완료! PDF 열기 / Download Unlocked PDF`) is enabled; clicking it downloads the chosen PDF.
- Unlocking once stores `lunamung_sub_unlocked_v2 = 1` in `localStorage`, so the same browser opens every other free PDF directly on later clicks.
- Paid/external links (Amazon, Kmong, YouTube, Instagram, Facebook, game) are **not** locked and open directly.
- No UI framework, no build step, no external script — the modal and logic live in `index.html`.

## History

- 2026-12-16 — hub created, 3-page free sample + 3 coloring books + workbook.
- 2026-12-21 — undated time-capsule booklets (4 PDFs) + Sub2Unlock modal + Story Cube DIY sample.
- 2026-12-22 — Treasure Hunt DIY sample (`84cdd79`).
- 2026-12-24 — 2027 Mandalart & 30-day punch card + Horumi EP1 banner (`38975e0`); Bungeoppang game (`18a2d9f`); 44px back button (`0fcec6c`).
- 2026-12-26 — 「첫 방문자 3초 규칙 · 5개 서랍」 개편: first screen holds 5 drawer cards (① 직장인 1분 쇼츠 ② 놀이·내기 게임 ③ 루나멍 키즈 ④ 컬러링북·전자책 ⑤ 타임캡슐·힐링), all old links/files preserved, new links added (SNS official handles, author page, 2 extra KDP books, 2 Kmong e-books, outdoor game EP1, Horumi EP1 video, 2 Pickle mini-apps). Backup of the previous `index.html`: `downloads/lunamung-hub-reorg/index_backup_2026-12-26.html`.
- 2026-12-27 — 동사형 5개 서랍 이름(`① 친구랑 놀기 ② 일상 공감 1분 ③ 아이와 배우기 ④ 책·스티커 보기 ⑤ 추억 남기기`) + 게임을 ①로 올린 순서 변경 + 상단 2027 신년 시즌 배너(`#newyear-banner`). 로컬 수정만 완료(커밋·push는 동엽 님 승인 후). 백업: `downloads/hub-reorg-2026-12-27/index_backup_2026-12-27.html`.
- 2026-12-28 — ③ 아이와 배우기 서랍 맨 앞에 「📔 우리 아이 첫 순간 다이어리」 무료 베타 카드(`./kids-diary/`) 추가. 새 파일 `kids-diary/index.html`(단일 파일), 의견 수집은 Google Form(비공개 응답, 이메일 수집 없음). 기존 카드·링크·5개 서랍 구조는 하나도 지우지 않음.
- 2026-12-28 (2) — ④ 책·스티커 보기 서랍 상단 카드에 「🎨 Cozy Seoul Cafe 무료 컬러 가이드」(`./cozy-seoul-cafe-guide/`) 추가, KDP 목록 아래 한 줄 안내 링크 추가. 새 폴더 `cozy-seoul-cafe-guide/`(`index.html` + `assets/` 표지·QR 3개). 기존 카드·링크·파일은 하나도 지우지 않음. 백업: `downloads/hub-reorg-2026-12-28/index_backup_2026-12-28.html`.

## Updating

Edit `index.html` and push to `main`; GitHub Pages deploys automatically (Deploy from a branch → `main` / root).
