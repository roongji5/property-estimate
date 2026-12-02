# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static single-file HTML/CSS with plain browser JavaScript (`web/report.html`). No build step, no server, no external CDN; it must open by double-clicking in Chrome (`file://`) and work offline. JavaScript stays at an ordinary CS undergraduate level (see AGENTS.md).

## Users

- Advising professor and graduation-project reviewers: evaluate the analysis process and code.
- Department students and general visitors at the graduation exhibition: look mainly at results and charts.
- Used both ways: presenters demo it on a projector, and the same file is handed in and read alone on a laptop.

## Product Purpose

Presentation report for the graduation project of the Big Data department, Dongyang Mirae University (team: 주지훈, 최재혁, 오민규). It gathers six analysis notebooks on Seoul apartment transaction prices into one browsable page: price/volume trends, apartment features, education and job-access factors, interest rates and policy (section 1, data analysis), and the district price forecast model and undervalued-area selection (section 2, prediction model and conclusion).

## Operating Context

- Flow: cover page (title, subtitle, team) → [내용보기] → menu with two sections → per-notebook large window with three tabs: full code, main code, visualizations.
- Content comes from `src/01~06_*.ipynb` and `outputs/*.png` (16 charts, prefixed by notebook number). Main code cells are chosen by the user.

## Capabilities and Constraints

- All UI text is Korean; Korean fonts must render (system fonts, no web fonts from CDN).
- Long Python code must stay readable both projected and on a laptop.
- Project title for the cover is not final yet (temporary: 서울시 아파트 실거래가 분석 및 저평가 지역 선정).

## Evidence on Hand

- Six notebooks in `src/`, sixteen result charts in `outputs/`. No other assets (logos, photos) exist; do not invent university branding.

## Product Principles

- Results must be stated without overstating causality, matching the notebooks.
- Charts and code are the content; the interface stays out of their way.
- Works the same projected in a room and read alone.

## Accessibility & Inclusion

- Readable from the back of a room on a projector: large type, strong contrast.
