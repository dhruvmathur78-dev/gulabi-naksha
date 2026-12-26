# Gulabi Naksha — Major Redesign Report (26 Dec 2026)

**Local only. Not pushed, not deployed.** Live site still shows the previous version.

## Dhruv ke 7 points — kya kiya
1. **Plot Board hata diya** — score wale plot cards, compare board, admin section aur unse judi saari logic remove. Budget finder aur Naksha Dost ab 6 boards ke 30 faydemand pockets sujhate hain (budget me kitna size aa sakta hai, ye estimate ke saath) — koi plot bikau nahi bataya jata, rate sirf pocket ke "Rate dekho" par khulta hai.
2. **Sidebar + alag pages** — Home, Site Map, Aane Wale Projects (naya alag page: Metro Phase-2, Northern Ring Road, elevated roads, Hi-Tech City, Medicity, land pooling — status/fayda/risk/source/date ke saath), 6 Faydemand Boards, Budget Se Plot Dhundho, Khasra Check, Rate Board, Plot Bechna Hai, Pehle Samjho, Sarkari Sources, Naksha Dost. Hash routing (`#/map`, `#/board/jagatpura` …) — ek time par ek page, back/forward aur deep link kaam karte hain, purane anchor links bhi sahi page par jaate hain. Mobile par hamburger sidebar + bottom navigation.
3. **Purana label wala shabd poori site, README aur presentation script se hataya** (grep zero). Sachchai wali bhasha rakhi hai: faydemand pocket guide, market estimate, DLC rate/reference, source + date, papers verify karo — koi estimate verified bikau plot nahi bataya gaya.
4. **Naya logo** — Gulabi arch (Jaipur darwaza) ke andar dashed naksha boundary aur location pin, sidebar ke upar aur browser favicon me.
5. **First page naya** — premium hero, saaf typography (Fraunces + Inter), corridor cards, "teen step" section, bharosa band. Koi badge/stamp bheed nahi.
6. **UI/UX** — refined maroon/pink/brass palette, consistent cards/buttons/spacing, active page sidebar me highlighted, page title topbar me.
7. **Map fix** — pehle Leaflet lambe page par load hota tha; ab map page khulne par hi init hota hai aur `invalidateSize` se size fix hota hai (blank map ki asli wajah). Leaflet CDN ke 3 fallback sources, tile-error par retry button + corridor board links, street/satellite toggle, 6 corridor zones aur project markers — zone click seedha us board page par le jaata hai.

## Tests
- JS syntax pass; local HTTP 200.
- Logic 12/12: 30 pockets, 6 boards, 7 projects, budget/chatbot pocket results bina per-sq-yd rate ke, greeting/Jagatpura/Vidhyadhar flows, 15 routes, legacy anchor mapping, map lazy-init.
- Leaflet CDN aur OpenStreetMap tile dono reachable (HTTP 200) sandbox se check kiye.
- Previews rendered hain (desktop + mobile), live screenshot nahi — headless browser sandbox me uplabdh nahi tha, isliye asal browser me visual check Dhruv ke OK ke baad live verification me hoga.

## Files
- `index.html`, `README.md` (updated), `PRESENTATION_SCRIPT.md` (purani script ka naya naam), ye report.
- Deliverables: `workspace/your_files/gulabi-naksha-redesign/` (preview-desktop, preview-mobile, index, report, zip).
