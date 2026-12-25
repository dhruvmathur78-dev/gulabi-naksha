# Gulabi Naksha

A clean, beginner-friendly website for Jaipur and outer urban Jaipur land decisions.

## What it does
- Shows upcoming projects on a Jaipur map with status: proposed, approved, under construction, or only reported.
- Shows demo plots with score, DLC rate vs market asking price, nearby project, distance, benefit and risk.
- Finds demo matches by purpose and budget: dream house, Airbnb/rental, independent flats, investment.
- DLC vs market price calculator with stamp-duty/registration estimate.
- Seller asking-range guide.
- Simple learning section: khasra, DLC, market price, project status, safe buying steps.
- Admin demo to add a project/plot with compulsory source note; saves in browser local storage.
- Hindi/English toggle for main hero text.
- Print/PDF plot report.

## Data honesty rule
Project status entries include source and checked date. Plot, khasra, DLC and market numbers marked **Demo** are sample numbers to show the flow. They must be replaced only after official verification from Bhu Naksha, Apna Khata, e-Panjiyan, JDA/Rajdharaa, RERA, RIICO, Metro or NHAI sources.

Never publish a real khasra, DLC rate or project alignment without source + date + verification status.

## Run locally
Open `index.html` in a browser, or run:

```bash
python3 -m http.server 8765
```

Then open `http://127.0.0.1:8765/`.

## Live version
- Real Jaipur map and sourced upcoming-project status.
- Real Khasra Check flow linking to official Bhu Naksha, Apna Khata, e-Panjiyan DLC and Rajdharaa GIS.
- Real Jaipur DLC reference rates with source/date; exact colony rate must be confirmed on e-Panjiyan.
- Demo plot cards remain clearly labelled until a real plot is verified.

## Next steps
1. Add verified real plot listings area by area.
2. Add Hindi/English chatbot for budget-based suggestions: dream house, Airbnb, independent flats, investment and selling guidance.

## Author
Dhruv Mathur
