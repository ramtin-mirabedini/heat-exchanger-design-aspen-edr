# Heat Exchanger Design & Rating — Lean Amine Cooler (E-102)

Process simulation, equipment design, and hydraulic rating of the **E-102 Lean Amine Cooler** (South Pars Phase 12, Unit 108 — Sulfur Recovery & Tail Gas Treatment Unit), comparing **Plate** and **Shell & Tube** heat exchanger configurations in **Aspen HYSYS** and **Aspen EDR**.

![Design Optimization Summary](docs/comparison-chart.png)

## Process Basis

| Parameter | Hot Side (`Lean Amine`, Streams 43 → 44) | Cold Side (`Seawater`, Streams 119 → 120) |
| --- | --- | --- |
| **Composition** | Aqueous MDEA with residual H₂S & CO₂ | Seawater (Utility) |
| **Inlet / Outlet Temp.** | 60.0 °C → 45.0 °C | 35.0 °C → ~40.0 °C *(39.58 °C in final EDR)* |
| **Inlet Pressure** | 4.00 bar(a) | 5.51 bar(a) |
| **Mass Flow Rate** | 186.17 kg/s *(670,226.99 kg/h)* | 523.47 kg/s *(1,884,503.99 kg/h)* |
| **Thermal Duty** | ~10.0 MW | ~10.0 MW |
| **Allowable ΔP** | 0.50 bar | 1.50 bar |

Thermodynamic properties and stream enthalpy balances were modeled in **Aspen HYSYS** using the **Acid Gas** fluid package (`MDEA–H₂O–H₂S–CO₂`), then transferred to **Aspen EDR** for mechanical sizing, fouling assignment, and hydraulic/vibration rating.

---

## Configuration 1: Plate Heat Exchanger (Titanium)

Titanium plates were selected due to seawater chloride pitting/crevice corrosion risks. Splitting the single initial exchanger into **two parallel units** halved the seawater port velocity and lifted the dirty surface margin from 2% to 12% without introducing maldistribution.

| Metric | Initial (1 Plate HX) | Optimized (2 Parallel Plate HXs) |
| --- | --- | --- |
| **Total Plates / Effective Area** | 175 plates · 626.5 m² | 342 plates (171/unit) · 647.8 m² |
| **Heat Duty** | 10.072 MW | 10.0138 MW |
| **Dirty / Clean Overall U** | 1123.5 / 2563.8 W/(m²·K) | 1197.0 / 2981.6 W/(m²·K) |
| **Seawater Port Velocity** | 4.18 m/s *(excessive flow warning > 500 kg/s)* | **2.09 m/s (-50%)** |
| **Seawater / Amine ΔP** | 1.313 bar / 0.250 bar | 1.475 bar / 0.287 bar |
| **Dirty Area Ratio (Overdesign)** | 1.02 (2%) | **1.12 (12%)** |
| **Chevron Angle / Maldistribution** | 60° | 65° · Zero maldistribution risk |

---

## Configuration 2: Shell & Tube Heat Exchanger (TEMA / API 660)

Starting from two parallel 4-pass shells with single-segmental baffles operating near the hydraulic limit (`ΔP_tube = 1.437 bar`, `v_tube = 3.28 m/s`), the geometry was consolidated and re-engineered into a **single 1600 mm ID shell, 2 tube passes, double-segmental baffles, 16"/20" nozzles, and a Square Impingement Plate**:

| Metric | Initial (2 Shells, 4-Pass, Single Seg.) | Optimized (1 Shell, 2-Pass, Double Seg.) |
| --- | --- | --- |
| **Shells / Tube Count / ID** | 2 parallel shells | 1 shell · 2,025 tubes · 1600 mm ID |
| **Tube-Side ΔP** | 1.437 bar *(marginal vs. 1.50 bar limit)* | **0.223 bar (-84%)** |
| **Shell-Side ΔP** | 0.282 bar | **0.141 bar (-50%)** |
| **Excess Surface Area** | Negative in intermediate sizing | **0%** *(thermally exact)* |
| **Vibration & Nozzle $\rho v^2$** | TEMA nozzle momentum & erosion warnings | **Zero critical warnings** *(16"/20" nozzles + impingement plate)* |

---

## Repository Layout

| Path | Contents |
| --- | --- |
| [`plate-heat-exchanger/`](plate-heat-exchanger/) | Aspen HYSYS flowsheet (`E102.hsc`) & Aspen EDR design/rating files (`E102-Design.EDR`, `E102-Rate.EDR`) |
| [`shell-and-tube/`](shell-and-tube/) | Aspen HYSYS flowsheet (`E102.hsc`) & Aspen EDR design/rating files (`E102-Design.EDR`, `E102-Rate.EDR`) |
| [`docs/`](docs/) | Design comparison chart, full technical report (`E102-Report-FA.pdf`), and presentation slides (`E102-Presentation-FA.pdf`) |

---

*Applied Heat Transfer course project — Department of Chemical and Petroleum Engineering, Sharif University of Technology (Ramtin Mirabedini & Mohammadreza Sanasiri).*
