# Gulabi Naksha — Jagatpura Faydemand Plot Board Report

Date: 25 Dec 2026
Status: **Local only. Live site unchanged hai.** GitHub push/deploy nahi hua; Dhruv ke OK ke baad hi hoga.
Live site: https://dhruvmathur78-dev.github.io/gulabi-naksha/ (abhi bina Faydemand Board ke)

## Dhruv ki correction (kya badla)
Pehle Pilot Board public listings ko bikau plot jaisa dikha raha tha. Dhruv ne kaha: jab koi puche "Jagatpura me plot chahiye" to sirf vo pockets dikhao jo aane wale time me beneficial ho sakte hain; rate tab batao jab user us pocket par click kare, vo bhi DLC rate + estimate; hum sidha bikau nahi dikha sakte kyunki humein khud confirm nahi hai.

Isliye poora for-sale/listing framing hata diya:
- Koi "asking price", seller listing card, source listing link, ya "verification pending" stamp nahi.
- Koi specific plot bikau/available nahi bataya gaya.
- Clear label: **"Ye bikau plot ki list nahi hai — faydemand area/pocket guide hai. Asli plot mile to papers se verify karo."**

## Naya concept: Jagatpura Faydemand Plot Board
5 beneficial pockets, pehle bina rate ke:
1. **Indira Gandhi Nagar — Main Road Side Pocket** (Score 88) — flats/home/investment; Jhalana elevated approved, start not confirmed.
2. **Sector 5 / Sector 10 Type RHB Pocket** (Score 84) — dream house/flats; planned sector demand.
3. **Jagatpura ROB / Jhalana Elevated Side Pocket** (Score 82) — investment/flats; approved, start not confirmed, premium caution.
4. **Education / Hospital Demand Side Pocket** (Score 86) — Airbnb/rental, flats, home; roz ki demand.
5. **Interior Budget Pocket** (Score 76) — dream house/long-term; entry kam, lekin road/services khud check karo.

Har card par pehle sirf: pocket name, score, best for, aane wale time me kyun faydemand, nearby project/demand + status, risk/caution, aur **"Rate dekho — DLC + estimate"** button. **Rate/price pehle nahi dikhta.**

## Click karne par kya khulta hai
- DLC rate: Indira Gandhi Nagar ₹16,700 interior / ₹20,900–25,100 main road per sq yd (e-Panjiyan checked 9 Dec 2026); ROB pocket me Jagatpura general ₹10,900–13,400 bhi.
- Market estimate range (pocket ke hisaab se, kul signals lagbhag ₹63,000–91,000/sq yd, Dec 2026 public asking-price signals par based) — kisi specific plot ka rate nahi.
- Premium over DLC approx.
- 115 / 180 / 294 sq yd example totals, stamp/registry estimate ke saath.
- Verification checklist: sector + plot number papers/layout se, size sq m + sq yd, road/facing, approval/lease + transfer charges, exact DLC, seller rate usi din confirm.

## Chatbot
- `Jagatpura me plot chahiye` → 5 faydemand pockets, bina rate ke, har pocket par "Rate dekho" button jo board par us pocket ka DLC + estimate kholta hai.
- `Indira Gandhi Nagar plot rate kya hai` → pehle pockets, rate pocket click par.
- Chatbot kabhi nahi kehta ki plot bikau/available hai.

## Map
Approximate beneficial zone circle rakha hai, label badal diya: "Jagatpura Beneficial Zone (approximate) — faydemand pocket guide hai, bikau plot ki list nahi."

## Tests
- JS syntax: pass.
- 5 pocket cards render; initial cards me koi rate/₹/asking/for-sale nahi; rate containers click se pehle empty.
- Chatbot: Jagatpura pockets bina rate, rate query par pocket-click guidance, greeting — sab pass (10/10 checks).
- Click simulation: Main Road pocket par DLC ₹20,900–25,100, estimate ₹78,000–91,000/sq yd, 115/180/294 sq yd example totals khule.
- Local HTTP: 200.

## Dhruv ke try karne ke examples
- Nav se **Faydemand Board** → cards bina rate ke dekho → kisi card par **Rate dekho** click karo.
- Chatbot me `Jagatpura me plot chahiye` → pocket ke **Rate dekho** button par click karo.
- Chatbot me `Indira Gandhi Nagar plot rate kya hai`.
- Map par Jagatpura side gold dashed circle.

## Limits
- Pocket scores guide hain, profit guarantee nahi.
- Market estimate range public asking signals par based hai, confirmed sale price nahi.
- Asli plot ki availability/rate humein confirm nahi — isliye bikau nahi dikhaya gaya.
- Demo Plot B ka demo rate (₹38,000/sq yd) ab bhi sample hai; Jagatpura estimate se bahut kam hai — demo data is update me change nahi kiya.
