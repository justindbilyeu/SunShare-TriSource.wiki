---

# 1) Subpage: Build Spec v1.0

**Page title:** `Home Node 2.0/Build Spec v1.0`  
**Paste:**

```markdown
[[SunShare Home Node™ 2.0]] • [[Home Node 2.0/Controls & I-O]] • [[Home Node 2.0/BOM & Vendors]] • [[Home Node 2.0/Test Plan & Data]] • [[Home Node 2.0/Safety & Compliance]]

# Home Node™ 2.0 — Build Spec v1.0

> **One-liner:** A cabinetized residential system that **softens**, **polishes**, and **reuses** water using **solar-aware controls**, a **compact MSSC** for greywater, and an **optionally thermal-assisted brine/RO add-on**. Success is measured by **kWh/m³**, **recovery (%)**, **nitrate drop**, and **ion balance**—not adjectives.

## Architecture (PFD)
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