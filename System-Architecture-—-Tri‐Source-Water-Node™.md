# 🧬 System Architecture — Tri-Source Water Node™

This page outlines the modular integration of the three primary subsystems:

- HydroLens™ (Atmospheric Water Generator)
- MSSC Node™ (Microbial Fertility Reactor)
- Solar Desalination Unit (SPMD or Hybrid RO)

Each module is solar-powered, and the system is designed to maximize thermal + microbial synergies.

---

## 🌐 System Flow Diagram

```mermaid
flowchart TD
    Air((Atmospheric Moisture))
    Solar((Sunlight))
    Saline[Brackish / Seawater]
    Greywater[Greywater / Runoff]

    AWH[HydroLens™ AWH]
    MSSC[MSSC Node™]
    SPMD[Solar Desalination]

    Potable[Potable Water Storage]
    NonPotable[Non-Potable Storage]
    Soil[Soil / Irrigation]
    Brine[Brine Mgmt / Halophytes]
    Compost[Nutrient Compost]

    Air --> AWH
    Saline --> SPMD
    Greywater --> MSSC

    AWH -->|Condensate| MSSC
    AWH -->|Potable| Potable
    MSSC -->|Treated Water| SPMD
    MSSC -->|Fertility Sludge| Compost
    MSSC -->|Non-Potable| NonPotable
    SPMD -->|Freshwater| Potable
    SPMD -->|Brine| Brine

    Compost --> Soil
    NonPotable --> Soil