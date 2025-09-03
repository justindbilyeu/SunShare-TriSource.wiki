[[SunShare Home Node™ 2.0]] • [[Community Node/Investor One-Pager]] • [[Community Node/BOM & Costs]] • [[Community Node/Site Screening Form]] • [[Community Node/Test & Monitoring]]

# Community Node™ v1.0 — School‑Anchored Micro‑Utility
*Updated: September 03, 2025*

> **Thesis:** Take the Home Node bones and **parallelize** them into a **1–5 m³/day** kit for schools and village clusters. Deliver potable water at taps on campus, reuse greywater in gardens via **MSSC**, and treat brine with a **lined wetland** (plan B: small MD + off‑haul). Publish three plots monthly: **SEC vs. recovery**, **nitrate/EC drop (MSSC)**, **brine EC & ion balance (NBS)**.

---

## 1) Right‑Sizing at a Glance
| Archetype | Users | Potable need (L/person·day) | Product (m³/day) | Brine @80% (m³/day) | PV (kW, 5 sun‑hr/day, 0.75 derate) | Battery (kWh, base) | Lined wetland (m² @ 5 cm/day) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Small school** | 265 | 3 | **0.80** | **0.200** | **0.45** | **0.35** | **4** |
| **Medium school** | 780 | 3 | **2.34** | **0.585** | **0.94** | **0.35** | **12** |
| **School + kiosk** | 1040 | 3 | **5.12** | **1.280** | **1.83** | **0.35** | **26** |

**Assumptions:** Brackish RO SEC ≈ 1.0 kWh/m³ + 0.2 kWh/m³ parasitics; MSSC + controls ≈ 0.7 kWh/day; PV derate 0.75. If **TDS ≤ ~2.5 g/L** and target recovery >90%, consider **EDR**; above that, lead with **RO@80–85%** with ERD and antiscalant.

---

## 2) Architecture (PFD)
```mermaid
flowchart LR
  PV[PV + Charge Controller] --> DC[DC Bus / Battery]
  DC --> P[Pumps & Controls]
  subgraph Intake
    W1[Brackish Well or Surface Intake] --> PT[Prefilter + Carbon]
  end
  PT --> Train{RO vs EDR}
  Train -- Permeate --> H[Potable Storage 1–2 days]
  Train -- Concentrate --> B[Brine Tank]
  H --> K1[Tap Stand #1]
  H --> K2[Tap Stand #2]
  H --> Kitchen[Kitchen Feed + UV/0.2 µm]
  subgraph MSSC / Reuse
    GW[Greywater from sinks/laundry] --> MSSC[MSSC Reactor (DO/ORP/EC/pH)]
    MSSC --> GWIrr[Subsurface Drip Garden]
  end
  B --> NBS[Lined Wetland + Halophytes + Sample Wells]
  NBS --> Salt[Salt harvest / offhaul / crystallize]
```
**Design notes:** 1–2 days potable storage; covered and lockable. Two to three tap stands with meters; dedicated kitchen branch with final polish/UV. Push high‑draw RO/ED to daylight hours; battery covers controls + MSSC aeration through the night.

---

## 3) Controls (State v0.1)
```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Produce: PV_ok && storage_low
  Produce --> Idle: storage_full || PV_low
  Idle --> MSSC_Aerate: gw_inflow || timer
  MSSC_Aerate --> Irrigate: ORP/DO in band && dwell_met
  Irrigate --> Idle: soil_moist_ok || volume_met
  Idle --> CIP: schedule || dP_high
  CIP --> Idle: complete && leak_clear
  [*] --> FaultSafe
  Produce --> FaultSafe: leak || sensor_fault
  MSSC_Aerate --> FaultSafe: leak || sensor_fault
  CIP --> FaultSafe: leak || sensor_fault
```
**Setpoints:** MSSC DO **2–6 mg/L**, ORP **+50 → +200 mV** with optional **0 → −50 mV** anoxic window; greywater dwell **24–48 h**; RO/ED recovery **80–92%** depending on feed; brine wetland HLR **5 cm/day** (lined).

---

## 4) Brine & NBS (permit‑ready)
- Brine volume \( V_b = \frac{1-R}{R} V_p \); at \( R=0.8 \Rightarrow V_b = 0.25 V_p \).
- Start HLR **5 cm/day**, size area \( A = V_b / 0.05 \) → see table above.
- Include: liner, overflow capture, inlet/outlet sample wells, halophyte palette, monthly **ion balance** (Cl⁻, SO₄²⁻, Na⁺, Ca²⁺, Mg²⁺).  
- **Plan B:** Small MD panel + solar evap to cut volume; quarterly salt off‑haul.

---

## 5) KPIs & Monitoring
- **Water:** SEC (kWh/m³), recovery (%), TDS in/out, microbiology on potable branch (monthly plates).  
- **MSSC:** nitrate (mg/L), EC, ORP, DO, CFU/16S snapshots.  
- **Brine/NBS:** ΔEC, ion balance, plant biomass; liner integrity checks.  
- **Uptime & Utilization:** hours running, liters dispensed per tap, downtime causes.

**CSV schema:** See [[Community Node/Test & Monitoring]].

---

## 6) 90‑Day First Install
- **Days 0–14:** Water tests, site MOU, choose RO vs EDR, confirm wetland pad.  
- **Days 15–45:** Build/shakedown in container or masonry room; SOPs in local language.  
- **Days 46–60:** Commission, train operators, baseline plots.  
- **Days 61–90:** Operate, upload CSVs, garden planting, impact report.

---

## 7) Costs & Models
See [[Community Node/BOM & Costs]] for size‑based BOM, capex bands, and opex. Revenue options: school service fee, kiosk pay‑as‑you‑fetch, CSR anchor.

---

## 8) Risks & Mitigations
- **Brine discharge:** lined wetland + monitoring; Plan B MD + off‑haul.  
- **Fouling:** pretreatment, anti‑scalant, CIP schedule.  
- **Ops continuity:** spare pumps/filters, remote alarms, operator stipend.

> **Why this wins:** school‑anchored trust, transparent data, modular deployment, and a brine plan investors won’t side‑eye.
