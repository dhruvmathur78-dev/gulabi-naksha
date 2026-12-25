# Gulabi Naksha — Demo Report

**Status: Approved by Dhruv for GitHub + deployment with real map/khasra-check/DLC reference.**

## What Dhruv asked
- Do all updates together, then give a demo.
- Dhruv will tell changes after seeing the demo.
- Then make a new GitHub repository and deploy.
- Website must be clean and neat for a person with no property knowledge.
- Help buyers and sellers of plots/properties.
- Scope: Jaipur and outer urban Jaipur only.
- After deployment, add a chatbot suggesting properties by person type and budget: Airbnb best place/rates, independent flats benefit by upcoming project, dream house within budget.
- Suggestions must use market/asking price, not depend only on government DLC rate.
- Map, khasra number and DLC correctness is critical; wrong data can flop the project.

## Redesign chosen by Dhruv
Dhruv chose **Gulabi Naksha — heritage construction look**: Pink City sandstone/maroon/brass colours, blueprint grid, Jaipur skyline arches, construction site-board cards, dashed plot-boundary cards, stamp-style status labels, and local section names (Site Map, Plot Board, Budget Se Plot, Rate Board, Plot Bechna Hai, Pehle Samjho, Sarkari Source Board). Tagline: “Plot lene se pehle, naksha samjho.”

## What was built in this demo
Update 1 + 2 + 3 + 4 combined into one demo:
- Jaipur map with street/satellite layers and filters: roads, metro, township/city, industrial, demo plots.
- Upcoming projects with status colours, benefit, risk, source and checked date:
  - Jaipur Metro Phase-2 — Approved
  - Jaipur North Ring Road — Proposed, approval sought
  - Sanganer Elevated Road — Under construction
  - Jhalana Bypass Elevated Road — Approved, start not confirmed
  - Hi-Tech City Bassi — Only reported/proposed
  - Medicity Ajmer Highway side — Only reported/proposed
  - JDA land pooling Shivdaspura/Tonk Road side — Work reported under way
  - 60 ft sector road — clearly marked demo example layer only
- 8 demo plots with score, size, demo DLC rate, demo market rate, premium over DLC, nearby project, distance, why good, and risk.
- Compare up to 3 plots.
- Budget/purpose finder for dream house, Airbnb, independent flats and investment.
- DLC vs market calculator with stamp-duty/registration estimate.
- Seller asking-range guide and document checklist.
- Beginner learning section and safe buying steps.
- Admin demo: add project/plot with compulsory source note; local browser storage; export JSON.
- Hindi/English toggle for main hero text.
- Print/PDF plot report.
- Official sources section: JDA, Rajdharaa/Urban GIS, Bhu Naksha, Apna Khata, e-Panjiyan, RERA, RIICO.

## Data correctness protection
- Real project status is separated from demo plot data.
- Demo plots are labelled “Demo plot”, “Khasra: demo only”, and “Do not buy on demo data”.
- No fake real khasra number or real DLC rate was invented.
- Project routes are approximate in the demo and the site says official alignment must be checked before buying.
- Admin form refuses to add an item without a source note.

## Testing done
- JavaScript syntax check passed with Node.
- Local HTTP server test returned HTTP 200.
- Checked key content is present: Metro Phase-2, demo plots, DLC vs market, Airbnb, admin demo, outer urban Jaipur.
- Fixed admin input escaping to avoid HTML injection in demo-added items.
- Fixed compare checkbox state after re-render.

## Real-data update before deployment
- Added Real Khasra Check: user enters tehsil, village and real khasra from papers; site gives exact official verification steps and links to Bhu Naksha Viewmap, Apna Khata, e-Panjiyan DLC and Rajdharaa GIS.
- Added real Jaipur DLC reference table for Indira Gandhi Nagar Jagatpura, Jagatpura, Mansarovar, Prithviraj Nagar, Vaishali Nagar and Vidhyadhar Nagar, reported from official e-Panjiyan and checked 9–15 Dec 2026, with exact-colony confirmation warning.
- Demo plot cards remain sample listings; no fake real khasra was invented.

## Not done yet
- No verified real plot listing dataset yet.
- Chatbot not added yet, as Dhruv said chatbot after deployment.
- Full Hindi translation of every section not done; hero toggle is demo.

## Next step
Dhruv checks the demo and tells changes. After changes, create new GitHub repo and deploy free, then add verified data area by area and the chatbot.
