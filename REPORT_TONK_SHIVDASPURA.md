# Gulabi Naksha — Tonk Road / Shivdaspura Faydemand Board Report

Date: 25 Dec 2026
Status: **Local only. Live site unchanged. GitHub push/deploy nahi hua — Dhruv ke OK ke baad hi hoga.**

## Kya banaya
- New section **“Tonk Road / Shivdaspura Faydemand Plot Board”** (`#pilotTonk`) + nav me “Tonk Board”, Jagatpura wala hi model.
- Clear label: *“Ye bikau plot ki list nahi hai — faydemand area/pocket guide hai.”* Koi specific plot bikau/available nahi bataya gaya.
- 5 faydemand pockets, **pehle bina rate ke**: Sitapura/Prahladpura Corridor (86), Shivdaspura Toll/Main Road (82), Bada Padampura Gated Township side (80), Interior Budget (68), Chandlai/Barkheda Watchlist (58). Card par best-for, kyun faydemand, nearby project + status, risk, aur **“Rate dekho — DLC + estimate”** button.
- **Rate sirf click par:** nearby Chaksu DLC reference (interior ₹4,500/sq m, main road up to ₹8,400/sq m ≈ ₹3,800–7,000/sq yd; Finobazaar summary, in force 5 Nov 2026) clearly labelled — **exact Shivdaspura DLC verified nahi hai, invent nahi kiya**. Market estimate ranges ordinary ₹24,000–30,000/sq yd signals par based (Shivdaspura/Chandlai middle ask ~₹28,964/sq yd, PropertyNivesh adverts 23–24 Dec 2026; Housing avg ~₹27,900/sq yd), premium gated ₹45,000/sq yd sold-out benchmark only (5 Dec 2026). Example totals 100/111/200 sq yd stamp estimate ke saath + verification checklist.
- Chatbot: `Tonk Road me plot chahiye` / `Shivdaspura me plot chahiye` → pockets bina rate ke, har pocket par Rate dekho button. Jagatpura aur budget flows same.
- Map par approximate beneficial zone circle (Shivdaspura side), exact plot point nahi.

## Important correction — land pooling status
- JDA land pooling Shivdaspura/Barkheda/Chandlai (~166 ha) par **Rajasthan High Court stay, April 2026** (Rajasthan Patrika 28 Apr 2026); outcome research me nahi mila.
- Site par har jagah correct kiya: projects list, map popup, Demo Plot A, chatbot status/guide. Purana “Work reported under way” hata diya.
- Land pooling ab **confirmed benefit nahi, risk/watchlist** hai. Khasra stayed scheme me hai ya nahi, JDA se likhit me confirm karne ki warning har jagah hai.
- Metro Phase-2 approved (Prahladpura to Todi Mod, target Sep 2031), lekin Shivdaspura Prahladpura end se aage hai — corridor fayda hai, station-next-door nahi. Ye bhi clear likha hai.
- Demo Plot A ke demo numbers bhi zyada realistic kiye: DLC demo ₹6,000, market demo ₹27,000/sq yd, status score kam.

## Risks jo board par dikhaye gaye
Khasra stayed pooling scheme ke andar · 90-A/conversion · JDA approved layout vs farm land · ring-road control line · Jaipur Junction se ~30 km · RERA/patta chain.

## Tests
- JS syntax pass; local HTTP 200.
- Logic tests 15/15: 5 pockets, initial cards/chatbot me koi ₹/rate nahi, koi for-sale claim nahi, stay warning present, Jagatpura flow theek, budget flow theek, click rate me Chaksu DLC reference label + estimate + 100/111/200 examples, project/demo status corrected, greeting theek.

## Dhruv ke try karne ke examples
Nav → **Tonk Board** → kisi pocket par **Rate dekho** click. Chatbot me: `Shivdaspura me plot chahiye` · `Tonk Road me plot chahiye` · `Jagatpura me plot chahiye` (purana flow check).

## Limits
- Exact Shivdaspura DLC abhi verified nahi — sirf nearby Chaksu reference hai, e-Panjiyan par exact colony/village confirm karna hoga.
- Market ranges asking-price signals hain, sale price nahi.
- Land-pooling stay ka outcome confirm nahi — JDA/court update aane par status badalna hoga.
