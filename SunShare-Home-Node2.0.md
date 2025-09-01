
# SunShare Home Node™ 2.0 — Build Spec v1.0
*Date: September 01, 2025* · *Owners: Justin & Sage*

> **One-liner:** A cabinetized residential system that **softens**, **polishes**, and **reuses** water using **solar-aware controls**, a **compact MSSC** for greywater, and an **optionally thermal-assisted brine/RO add-on**. Success is measured by **kWh/m³**, **recovery (%)**, **nitrate drop**, and **ion balance**—not adjectives.

---

## 1) Overview
- **Problem:** Hard, mineral-rich water; nitrates in irrigation; greywater wasted; brine disposal hand-waved.
- **Answer:** A modular cabinet with three loops:
  1) **Potable loop:** City/well → Softener → (optional RO) → Kitchen tap (+ fluoride cartridge if needed).
  2) **Greywater loop:** Laundry/bath → **MSSC mini** → subsurface drip irrigation.
  3) **Brine/thermal branch (R&D):** Salt-loop regeneration with optional **SPMD/thermal assist**; small MD panel trial if desired.

---

## 2) Architecture (PFD)
```mermaid
flowchart LR
  A[PV/DC Bus] --> C[Controller]
  subgraph Potable Loop
    IN[(City/Well)] --> S[Salt-Loop Softener]
    S --> RO{RO Module?}
    RO -- Yes --> ROP[RO Permeate -> Tap]
    RO -- No --> K[Polished to Tap]
    FLC{Fluoride risk?} -->|Yes| FA[Fluoride Cartridge]
    S --> FLC
    FA --> K
  end
  subgraph Greywater Loop
    LGW[(Laundry/Bath)] --> PF[Prefilter Screen]
    PF --> MSSC[MSSC Mini (DO/ORP/EC/pH)]
    MSSC --> IRR[Subsurface Drip Bed]
  end
  subgraph Brine/Heat Branch (R&D)
    S --> BR[Brine Tank]
    HTR{Thermal Assist?} -->|Yes| HX[Coil from PVT/Solar Thermal]
    BR --> HX --> BR2[Heated Brine -> Regen]
    BR -. ambient regen .-> BR2
    MD{MD Panel?} -->|Trial| MDP[Small MD Panel]
    BR -. optional .-> MD
  end
  C <-- sensors/relays --> S
  C <-- sensors/relays --> RO
  C <-- sensors/relays --> MSSC
  C <-- sensors/relays --> BR
```

---

## 3) Product Tiers (Good/Better/Best)

| Tier | For whom | Modules | Outcome |
|---|---|---|---|
| **HN-Lite** | City/well, high hardness, basic reuse | Softener + MSSC mini + AI Load Controller (v0.1) | Soft water to home; greywater → irrig.; nitrate/EC down in outflow |
| **HN-Plus** *(recommended MVP)* | Adds high-quality drinking water | HN-Lite + compact RO (50–200 GPD) | Same as Lite + RO tap; full data logging |
| **HN-Prime** *(pilot)* | R&D showcase & data capture | HN-Plus + SPMD/thermal brine assist + trial MD panel | Demonstrates salt savings & ZLD/MLD options |

---

## 4) Controls (v0.1 State Machine)

**Inputs:** tank levels, inlet/outlet EC, hardness proxy, pH/ORP/DO (MSSC), flow, leak tray float, PV power window.  
**States:** *Idle, Soften, RO-Make, MSSC-Aerate, Irrigate, Regen, FaultSafe.*

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Soften: demand && PV_ok
  Soften --> RO_Make: drinking_low && PV_ok
  RO_Make --> Idle: storage_full || PV_low
  Idle --> MSSC_Aerate: gw_inflow || timer
  MSSC_Aerate --> Irrigate: ORP/DO in band && dwell_met
  Irrigate --> Idle: soil_moist_ok || volume_met
  Idle --> Regen: capacity_hit || schedule
  Regen --> Idle: regen_done && leak_clear
  [*] --> FaultSafe
  Soften --> FaultSafe: leak || sensor_fault
  RO_Make --> FaultSafe: leak || sensor_fault
  MSSC_Aerate --> FaultSafe: leak || sensor_fault
  Regen --> FaultSafe: leak || sensor_fault
```

**Setpoint bands:**  
- MSSC aerobic polish: **DO 2–6 mg/L**, **ORP +50 → +200 mV**; for nitrate conversion, allow **anoxic window** (0 → −50 mV) using aeration duty.  
- Greywater: target **24–48 h** residence; subsurface drip only.  
- Brine regen: log **salt mass/cycle**, **temp**, **hardness leakage**; compare ambient vs. heated.

---

## 5) Plumbing (at a glance)
- **Potable:** City/Well → Softener → (Fluoride cartridge if needed) → RO(optional) → Tap. Backflow preventer on makeup; GFCI and leak tray interlock.
- **Greywater:** Laundry/Bath → Screen → MSSC → Subsurface drip; include isolation valves and sample ports pre/post MSSC.
- **Brine:** Softener brine tank with tee to **thermal coil (Prime)**; bypass for ambient regen; optional small MD loop for trials.

---

## 6) Pilot BOM (indicative)

| Subsystem | Example Parts | Notes |
|---|---|---|
| Softener | 32k–48k grain valve/head, resin tank, brine tank | Standard salt-loop; service bypass |
| RO (Plus/Prime) | 50–200 GPD kit + remineralizer | Under-sink or cabinet mount |
| MSSC Mini | 10–20 L tank, air pump & diffusers, ORP/DO/EC/pH probes | Access port for dosing/sampling |
| Sensors & I/O | EC, pH, ORP, DO, flow, level, leak float | 4–20 mA or Modbus; SD logging |
| Controller | Small PLC or industrial SBC + relays | Manual/Auto switches |
| Cabinet | 24″×36″×14″ wall cabinet (garage) *or* 36″sq yard enclosure | Drip tray, GFCI |
| R&D (Prime) | SPMD/thermal coil, small MD panel | Comparative trials |

*(Cost bands: HN-Lite ≈ $1.8–3.0k; HN-Plus ≈ $2.1–3.5k; HN-Prime pilot ≈ $2.5–4.4k, ex-install.)*

---

## 7) Test Plan (30–60 days)

- **Week 1:** Commission potable loop. Log **hardness (CaCO₃)** in/out, **TDS**, RO flow, pump power → **SEC**.  
- **Week 2:** Commission MSSC. Log **nitrate**, **EC**, **ORP**, **DO**, and **plate counts/16S snapshots**; confirm **24–48 h** dwell.  
- **Week 3:** Brine trials (Prime). Compare **salt/cycle** and **leakage** with/without heat; if MD present, record **distillate rate** and **ion balance**.

**Publishables:** three plots → (1) Hardness/TDS before–after; (2) Nitrate/EC drop across MSSC; (3) Brine salt use vs. temperature (and MD yield if used).

---

## 8) Safety & Compliance
- Anti-cross-connection: **NSF 61** components; backflow preventer on city tie-in.  
- Electrical: **GFCI**, leak tray float → master relay kill.  
- Greywater: **subsurface drip only**; label **non-potable** outlets; local code check.  
- Sampling ports before/after MSSC; clear labels and SOPs.

---

## 9) Implementation Checklist
- [ ] Choose SKU: **HN-Plus recommended** for fastest homeowner win.  
- [ ] Pick footprint: **Garage Wall** or **Yard Pad** enclosure.  
- [ ] Confirm fluoride need (local assay) → install cartridge if required.  
- [ ] Approve BOM & wiring → purchase.  
- [ ] Build cabinet; wire **State Machine v0.1**; enable SD logging.  
- [ ] Commission potable loop and capture baseline plots.  
- [ ] Commission MSSC greywater; verify DO/ORP windowing and residence.  
- [ ] (Prime) Run brine/thermal and MD trials; publish comparative plots.

---

## 10) Data Schema (CSV headers)
`timestamp, state, pv_ok, flow_in_lpm, flow_ro_lpm, tank_level_pct, ec_in_uS, ec_out_uS, ph, orp_mV, do_mgL, nitrate_mgL, hardness_in_mgL, hardness_out_mgL, t_brine_C, salt_used_g, leak, notes`

---

## 11) Files & Diagrams
- **PFD Mermaid (this page)**
- **State machine diagram (this page)**
- **Downloadable assets:** wiring list, I/O map, P&ID (to be added after SKU selection)

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Soften: demand && PV_ok
  Soften --> RO_Make: drinking_low && PV_ok
  RO_Make --> Idle: storage_full || PV_low
  Idle --> MSSC_Aerate: gw_inflow || timer
  MSSC_Aerate --> Irrigate: ORP/DO in band && dwell_met
  Irrigate --> Idle: soil_moist_ok || volume_met
  Idle --> Regen: capacity_hit || schedule
  Regen --> Idle: regen_done && leak_clear
  [*] --> FaultSafe
  Soften --> FaultSafe: leak || sensor_fault
  RO_Make --> FaultSafe: leak || sensor_fault
  MSSC_Aerate --> FaultSafe: leak || sensor_fault
  Regen --> FaultSafe: leak || sensor_fault
```

---

## 12) Resonant Check
- **Clarity:** three loops, one cabinet, three plots.  
- **Coherence:** membranes, microbes, thermal assist play distinct roles.  
- **Deployment:** 60-day plan with publishable data that a homeowner and a regulator can both respect.
