# Gulabi Naksha — Visual Overhaul V2 Report

**Local only. Not pushed to GitHub, not deployed.** Live site still shows the previous version until Dhruv checks this preview and gives OK.

## Why
Dhruv said the redesign still looked the same in design and asked for it to be more attractive. V2 changes the visual language drastically while keeping sidebar/pages, all data, chatbot, map fix, no plot board, and zero "demo" wording.

## What changed
- **New direction: premium modern proptech editorial.** Warm ivory background with soft pink/amber glows, deep plum-ink text, vivid gulabi pink → coral → amber gradients. Heritage site-board/stamp look removed.
- **Hero rebuilt:** asymmetric two-column layout, huge Fraunces display type — "Jaipur me plot? Pehle *naksha,* phir paisa." with gradient word, pill CTAs, trust check row.
- **Layered visual card:** plum-to-pink gradient panel with naksha grid, Jaipur arch illustration (SVG), skyline silhouette, corridor pins, and floating glass cards — Metro Phase-2 Approved, DLC vs Market, 30 faydemand pockets. No fake photos or users.
- **Marquee strip** of corridors + projects, and a **dark stats band** (6 corridors / 30 pockets / 7 projects / 100% source+date).
- **Bento corridor grid:** each of the 6 corridors is a large gradient card in its own colour with big index number (01–06), hover lift, pill "Board kholo".
- **Sidebar:** sleek near-black plum, active item is a pink-coral gradient pill with glow; logo retained at top.
- **All pages restyled consistently:** rounded-3xl cards with soft shadows, pill buttons/tags, gradient score circles, soft amber note panels (no dashed borders), timeline-style project cards with pink/amber accent bars, rounded inputs with pink focus ring, dark plum table headers, dark rounded footer, gradient chatbot button/panel.
- **Map:** thick white frame, large radius, soft shadow — lazy init + invalidateSize fix from V1 retained.
- **Mobile:** floating dark glass bottom-nav pill with gradient active tab; hero stacks, visual card and floating cards retained.

## Kept intact
Sidebar + separate hash-routed pages, Aane Wale Projects page, 6 Faydemand Boards (rate only on click, no plot shown for sale), Budget finder and Naksha Dost suggesting pockets, Khasra Check official links, DLC table/calculator, seller guide, sources. Honesty labels (estimate / DLC reference / source + date) unchanged.

## Tests
- JS syntax check: pass (`node --check`).
- Local HTTP: 200.
- Routes present: home, map, projects, budget, khasra, rate, sell, learn, sources, all 6 boards.
- Chatbot functions and map lazy-init/invalidateSize present.
- "demo" word count in index.html: 0. "Plot Board": 0.

## Previews
Rendered previews (not live screenshots — no headless browser in sandbox):
- `workspace/your_files/gulabi-naksha-redesign-v2/preview-desktop.png`
- `workspace/your_files/gulabi-naksha-redesign-v2/preview-mobile.png`

Real visual + map check will happen on live verification after Dhruv's OK to push/deploy.
