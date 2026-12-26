# Gulabi Naksha — Company-Ready Polish Report

**Local only. Not pushed to GitHub, not deployed.** Live site still shows the previous version (chatbot + 6 Faydemand Boards) until Dhruv approves.

## What was done

1. **Bug-hunter round** — tested as a user and as a bug hunter: all 6 Faydemand Boards, Naksha Dost chatbot flows, Budget finder, DLC calculator, seller guide, compare, Real Khasra Check, admin demo, anchors/links, escaping, mobile nav, demo-data realism, outdated copy.
2. **README.md rewritten** — problem, features, live link, tech, data-honesty rules, sources, run-locally, screenshots placeholder, roadmap. No invented metrics or user counts.
3. **DEMO_SCRIPT.md** — 90-second company demo script in Hinglish + English, with answers for likely questions (real plots? rate sahi hai? Zona se alag kya hai?).

## Bugs found and fixed

1. **Negative/zero inputs accepted** — calculator, seller guide and budget finder accepted negative values and produced nonsense totals. Now all require values above zero, with a clear error message; number inputs also got `min="1"`.
2. **Corrupted localStorage could crash the whole page** — admin items were parsed with unguarded `JSON.parse`; bad saved data would stop all JavaScript. Now wrapped in try/catch with shape filtering.
3. **Nav overflow on mobile** — 14 nav links (6 boards + sections) wrapped into a tall header. Nav is now a single horizontally scrollable row on small screens, and sections got `scroll-margin-top` so anchor jumps are not hidden under the sticky header.
4. **External links missing `rel="noopener noreferrer"`** — all 14 `target="_blank"` links fixed.
5. **Demo rates misleadingly low** — Jagatpura demo market ₹38,000/sq yd vs Dec 2026 signals ₹63,000–91,000; Vidhyadhar demo ₹45,000 vs ₹65,000–1,10,000 signals. Demo plots B/F/G/H and Kalwar demo aligned to signal ranges (still clearly labelled demo, sizes adjusted so totals stay realistic), with a note on the Plot Board that demo numbers are aligned to Dec 2026 signals and are not listings.
6. **Admin coordinates not range-checked** — latitude/longitude outside valid ranges now rejected.
7. **Export object URL never revoked** — minor memory leak fixed.
8. **Modal did not close on Esc** — Esc now closes both chatbot and detail modal.

Checked and found OK: all internal anchors resolve, no duplicate element IDs in rendered boards, khasra/admin/chat user text is escaped, chatbot pocket replies show no rates and no for-sale claim, no outdated "chatbot after deployment" copy remains, no API key or secret in the file.

## Using what / how

- Plain HTML/CSS/vanilla JS edits in `index.html`; no new dependency, no API key, no fake data.
- Demo-rate alignment used the same Dec 2026 public asking signals already cited on the Faydemand Boards.
- Preview is a rendered summary card, labelled "not a live screenshot".

## Tests

- JavaScript syntax check: **pass** (`node --check` on extracted script).
- Local HTTP server: **200**.
- Logic checks: **12/12 pass** (6 boards present, pocket IDs, anchors resolve, rel=noopener on all external links, negative-input guards, budget guard, localStorage guard, nav scroll + scroll-margin, demo-rate realism, khasra escaping, chatbot present, no secret pattern).

## Files

- `index.html`, `README.md`, `DEMO_SCRIPT.md`, `REPORT_POLISH.md` in `workspace/projects/land-map-website/`
- Deliverables (preview, copies, zip) in `workspace/your_files/gulabi-naksha-polish/`

**Confirm: not pushed, not deployed.** Next step is Dhruv's check, then push/deploy on his OK.
