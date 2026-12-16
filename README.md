# NEC 2023–2026 Residential Electrical Sizing Reference

A concise, quick-reference sheet of core **NFPA 70 (National Electrical Code)** residential sizing formulas used for home electrification, 100A/200A panel load checks, Level 2 EV charging, and solar/battery planning.

> **Interactive Browser Calculators:** All formulas below are implemented as free, no-signup interactive calculators at **[Modern Power Lab](https://modernpowerlab.com/)**.

---

## 1. Continuous Load 125% Rule (NEC 210.20(A) & 625.41)
Continuous loads (running 3+ hours, such as Level 2 EV chargers and solar inverters) require conductor and overcurrent protection sized at **125%** of continuous amperage:

- `Breaker Size (A) >= Continuous Load (A) × 1.25`
- Example: A **40A** continuous EV charger requires a **50A** circuit breaker (`40A × 1.25 = 50A`) and minimum **6 AWG** copper (NM-B) or **8 AWG** copper (THHN at 75°C).
- Example: A **48A** hardwired EV charger requires a **60A** circuit breaker (`48A × 1.25 = 60A`) and minimum **6 AWG** copper THHN (75°C).

Interactive tool: [EV Charger Breaker & Wire Sizing Calculator](https://modernpowerlab.com/what-size-breaker-for-40-amp-ev-charger/)

---

## 2. Common Copper AWG Ampacity & Standard Breakers (NEC Table 310.16)

| Copper AWG | 60°C (NM-B / Romex) | 75°C (THHN / Wet-Rated) | Typical Max Breaker |
| :---: | :---: | :---: | :---: |
| **14 AWG** | 15 A | 20 A* | 15 A *(NEC 240.4(D))* |
| **12 AWG** | 20 A | 25 A* | 20 A *(NEC 240.4(D))* |
| **10 AWG** | 30 A | 35 A* | 30 A *(NEC 240.4(D))* |
| **8 AWG** | 40 A | 50 A | 40 A (NM-B) / 50 A (THHN) |
| **6 AWG** | 55 A | 65 A | 50 A (NM-B) / 60 A (THHN) |
| **4 AWG** | 70 A | 85 A | 70 A / 80 A |
| **2 AWG** | 95 A | 115 A | 100 A |

*\*Subject to NEC 240.4(D) small-conductor overcurrent limits.*

Full interactive copper & aluminum chart: [NEC Wire Size & Breaker Sizing Chart](https://modernpowerlab.com/wire-gauge-breaker-sizing-chart/)

---

## 3. Residential Optional Load Calculation (NEC 220.83)
For existing dwelling units adding new loads (EV charger, heat pump, induction range):
1. General lighting: `3 VA × Heated Sq. Ft.`
2. Small appliance & laundry branch circuits: `1,500 VA` per circuit
3. Nameplate VA of all fastened-in-place appliances
4. Apply **100%** to the first `8,000 VA` + **40%** to the remainder
5. Add the larger of heating or A/C load at **100%** (or 65% where applicable)
6. Divide total VA by `240 V` to determine total required service amperage

Interactive tools:
- [Residential Electrical Load Calculator (NEC 220.83)](https://modernpowerlab.com/residential-electrical-load-calculator/)
- [100A Panel Feasibility & EVEMS Calculator (NEC 750)](https://modernpowerlab.com/can-100a-panel-handle-heat-pump-and-ev-charger/)

---

## 4. Solar & Off-Grid Battery References
- **NEC 705.12 (120% Busbar Rule):** `Main Breaker (A) + Solar Backfeed Breaker (A) <= Busbar Rating (A) × 1.20`
- **NEC 750 EVEMS Guide:** [Smart Load Management for 100A Panels](https://modernpowerlab.com/nec-750-evems-smart-load-guide/)
- **Grounding & Bonding:** [NEC 250 Grounding vs. Bonding Reference](https://modernpowerlab.com/grounding-vs-bonding-nec-250/)
- **Battery & Solar Sizing:** [Solar Panel & LiFePO4 Battery Storage Calculator](https://modernpowerlab.com/solar-panel-battery-storage-calculator/)

---

## Disclaimer
For educational and preliminary planning reference only. Always verify local state NEC edition adoption and Authority Having Jurisdiction (AHJ) amendments with a licensed electrician.
