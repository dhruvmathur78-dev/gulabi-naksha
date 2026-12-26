# Gulabi Naksha

**Plot lene se pehle, naksha samjho.**

Gulabi Naksha is a beginner-friendly website for people who want to buy or sell a plot in **Jaipur and outer urban Jaipur**. It joins three things that are normally scattered across different portals and rumours:

1. **The plot today** — khasra number guidance, official record-check links, and DLC rate.
2. **The real price** — DLC rate vs market asking price, because sellers usually charge well above DLC.
3. **What is coming tomorrow** — upcoming projects (metro, ring road, elevated roads, townships) with their honest status: approved, under construction, proposed, only reported, or stayed.

**Live website:** https://dhruvmathur78-dev.github.io/gulabi-naksha/

## The problem

A first-time plot buyer in Jaipur faces three traps:

- **DLC rate is not the market price.** Stamp duty is charged on the higher of the two, but buyers often budget only on DLC and get a shock at registry.
- **Project rumours inflate prices.** A seller says "metro/ring road/Hi-Tech City aa raha hai" and charges a confirmed-project premium for a project that may only be reported in a newspaper.
- **Records are scattered.** Khasra map is on Bhu Naksha, jamabandi on Apna Khata, DLC on e-Panjiyan, land use on Rajdharaa GIS, approvals with JDA/RERA. A beginner does not know where to check what.

Gulabi Naksha explains all of this in simple Hindi/Hinglish/English, in a sidebar app with separate pages for the map, upcoming projects, each corridor board and every tool — with source and date shown.

## Features

- **Sidebar app shell** — Home, Site Map, Aane Wale Projects, 6 Faydemand Boards, Budget Se Plot Dhundho, Khasra Check, Rate Board, Plot Bechna Hai, Pehle Samjho and Sarkari Sources, each as its own page (hash routing with deep links). Mobile gets a collapsible sidebar and bottom navigation.
- **Site Map** — Jaipur map (street + satellite) with upcoming-project lines/markers and approximate Faydemand corridor zones. The map initialises when its page opens, with CDN fallbacks and a retry option if tiles cannot load.
- **Aane Wale Projects** — Metro Phase-2, Northern Ring Road, elevated roads, Hi-Tech City, Medicity and land pooling, each with honest status, benefit, risk, source and date.
- **Real Khasra Check** — enter district/tehsil/village/khasra from the seller's papers and get a step-by-step verification checklist with official links (Bhu Naksha, Apna Khata, e-Panjiyan, Rajdharaa GIS). The site never invents a khasra number.
- **Real DLC reference table** — Jaipur residential DLC rates with source and checked date; exact colony rate must be confirmed on e-Panjiyan.
- **6 Faydemand Boards** — Jagatpura, Tonk Road/Shivdaspura, Ajmer Road, Sikar Road, Agra Road and Delhi Road. Each board shows 5 beneficial pockets **first without rates**, with best-for, why beneficial, nearby project + status, and risk. Rate (DLC + market estimate + example totals) appears only after clicking "Rate dekho". These boards are **not a for-sale plot list** — no specific plot is claimed available.
- **Naksha Dost chatbot** — rule-based, no API key, Hindi/Hinglish/English. Ask "Jagatpura me plot chahiye", "60 lakh me ghar ke liye plot", "Airbnb ke liye best jagah", "khasra aur DLC samjhao" or "plot bechna hai". Pocket replies show no rates first and never claim a plot is for sale.
- **Budget Se Plot Dhundho** — purpose (dream house / Airbnb / independent flats / investment) + budget + side → top Faydemand pockets with the plot size that fits the budget at market estimate; rates open only on the pocket detail.
- **Rate Board calculator** — DLC value vs market value, premium over DLC, stamp duty + registration estimate.
- **Seller guide** — asking-range estimate and document checklist.
- **Pehle Samjho** — beginner learning: khasra, DLC, market price, project status labels, safe buying steps.
- Hindi/English hero toggle, print/PDF plot report, mobile-friendly layout.

## Tech

- Single static `index.html` — HTML, CSS, vanilla JavaScript. No build step, no backend, no API key.
- [Leaflet](https://leafletjs.com/) + OpenStreetMap / Esri satellite tiles for the map.
- Hosted free on GitHub Pages.

## Data honesty rules

This project follows strict rules, because wrong land data can cost a family its savings:

- **No plot is shown as for sale.** The site guides buyers to beneficial pockets/areas; it never invents a khasra number, owner or seller price, and every rate is labelled DLC rate/reference or market estimate with source and date.
- **No invented data.** Real khasra numbers, owner names, DLC rates, market prices and project alignments are shown only with source + date, or clearly labelled as a reference/estimate.
- **Project status is shown honestly.** Approved ≠ under construction ≠ proposed ≠ only reported ≠ stayed. Watchlist projects carry a "premium mat do" (do not pay a premium) warning.
- **Faydemand pockets are guides, not listings.** Availability of any specific plot is not claimed.
- **DLC references are labelled.** Where the exact colony DLC was not verified, the site says so and points to e-Panjiyan for confirmation.
- Market estimates come from public asking-price signals (Dec 2026) and are labelled as estimates, not sale prices or guarantees. No profit is promised anywhere.

Official sources used/linked: Bhu Naksha, Apna Khata, e-Panjiyan (DLC), Rajdharaa Urban GIS, JDA, Rajasthan RERA, RIICO, Jaipur Metro, NHAI.

## Run locally

Open `index.html` in a browser, or:

```bash
python3 -m http.server 8765
```

Then open `http://127.0.0.1:8765/`.

## Screenshots

_Add screenshots here before sharing widely: hero, Site Map, one Faydemand Board (before/after "Rate dekho"), Naksha Dost chatbot, calculator._

## Roadmap

1. Verified real plot listings, area by area — only after khasra + papers + DLC + seller price verification, with seller permission.
2. Real khasra search inside the site via official permission or a licensed data API (backend proxy so no key is exposed in the frontend).
3. AI upgrade for Naksha Dost (key entered by the owner in host settings, never in code).
4. Saved shortlists, price-alert subscriptions, and broker/seller submission flow with verification queue.

## Author

Dhruv Mathur — MCA student, Jaipur. Built as a company-ready portfolio project: real problem, real public data with sources, honest status labels, and a chatbot a first-time buyer can actually talk to.
