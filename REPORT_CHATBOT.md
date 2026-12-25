# Gulabi Naksha — Naksha Dost Chatbot Update Report

Date: 25 Dec 2026

## Local vs live (sabse pehle)
- **Local only.** Chatbot sirf is computer ki file `workspace/projects/land-map-website/index.html` me add hua hai.
- **GitHub par push nahi hua. Deploy nahi hua.**
- Live website https://dhruvmathur78-dev.github.io/gulabi-naksha/ abhi purani hai — wahan chatbot nahi dikhega.
- Dhruv report/preview check karke OK bolega, tabhi push/deploy hoga.
- India Property Register API skip hai — koi signup, koi API key, koi external AI call nahi.

## Kya banaya
- **Naksha Dost** floating chatbot: bottom-right button, chat panel, close (×) button, Esc se band, mobile-friendly size (phone par poori screen nahi gherta), accessible labels.
- Hero me bhi “Naksha Dost se poochho” button.
- Rule-based smart assistant — page ke existing projects/demo plots/DLC guidance se jawab deta hai. Koi key nahi, koi bahar call nahi.
- Languages: English, Hindi (Devanagari), Hinglish. Greetings: hii, hello, namaste, namaskar, नमस्ते.
- Guided flow: purpose → budget → side/area → result. Quick chips + free-text dono.
- Budget samajhta hai: `60 lakh`, `50 lac`, `1 crore`, `₹75,00,000`, `60 लाख`.
- Results: top 3 existing demo plots, existing score logic se rank; demo asking price, DLC premium, stamp/registration estimate, total estimate, kyun achha, risk, nearby project + status. Buttons: Details, Map par dekho, Rate calculator, Budget finder, Khasra check.
- Area guidance: Airbnb best place (Sitapura/Airport, Jagatpura, Vidhyadhar Nagar), independent flats beneficial areas, dream house, investment — project status ki caution ke saath.
- Khasra/DLC simple explanation + Real Khasra Check / Rate Board buttons.
- Vidhyadhar Nagar: clear kiya ki wahan sector/block + JDA plot number hota hai, khasra revenue village se aata hai — dono alag hain.
- Seller flow: plot size → nearby market rate → asking range guide + documents checklist + Seller guide button.
- Safety: user text escape hota hai (HTML/script injection nahi chalta); unrelated/code/API-key sawal par politely mana karke Jaipur plot help par wapas lata hai.
- Finder/footer copy update: ab “chatbot after deployment” nahi, Naksha Dost present hai (local build me).

## Data honesty
- Suggestions **demo/sample plots** par hain, clearly labelled. Real khasra, owner ya seller price invent nahi kiya.
- Suggestion sirf DLC par nahi: market asking price + DLC premium + stamp estimate teeno dikhte hain.
- Koi profit/income guarantee nahi; proposed/reported project par confirmed-project price na dene ki warning hai.

## Khud test karne ke exact examples
Local file kholo, bottom-right **💬 Naksha Dost** dabao, phir ek-ek karke likho:
1. `hii`
2. `60 lakh me ghar ke liye plot chahiye` → phir chip `Any side`
3. `Airbnb ke liye best place kahan hai`
4. `independent flats kahan beneficial honge`
5. `investment 1 crore ajmer road`
6. `khasra number kya hota hai`
7. `DLC rate kya hai`
8. `Vidhyadhar Nagar me khasra number milega kya`
9. `plot bechna hai` → `200` → `30000`
10. `मुझे घर के लिए 60 लाख में प्लॉट चाहिए` → `any side`
11. `movie suggest karo` (politely mana karega)

## Tests (Muse ne chalaye)
- JavaScript syntax check: pass.
- Chatbot logic tests: **21/21 pass** — budget parsing (60 lakh / 1 crore / 50 lac / ₹75,00,000), greetings (hii, namaskar, नमस्ते), Hinglish dream house 60 lakh, Airbnb guide, flats guide, investment 1 crore Ajmer Road, khasra, DLC, Vidhyadhar Nagar JDA vs khasra, seller flow, unrelated decline, API-key decline, XSS text not injected, Hindi dream house, guided flow.
- Local HTTP server: **HTTP 200** (70,670 bytes), Naksha Dost present.
- Preview image rendered preview hai (labelled), live screenshot nahi — kyunki chatbot abhi live nahi hai.

## Limits
- Rule-based hai, real AI nahi — ajeeb/complex sawal par guided options par le jayega.
- Demo plots hi suggest karta hai; verified real listings aane par data badalna hoga.
- Stamp estimate approximate hai; exact DLC/charges e-Panjiyan par confirm karne ko kehta hai.
- Chat history save nahi hoti; page refresh par nayi chat shuru hoti hai.

## Files changed (local only)
- `workspace/projects/land-map-website/index.html` — chatbot CSS/HTML/JS + finder/footer/hero copy.
- `workspace/projects/land-map-website/README.md` — chatbot note, next steps.
- `workspace/projects/land-map-website/REPORT_CHATBOT.md` — ye report.
- Preview pack: `workspace/your_files/gulabi-naksha-chatbot/` (index.html copy, report copy, preview.png, zip).
