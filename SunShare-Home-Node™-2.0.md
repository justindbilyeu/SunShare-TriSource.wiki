# SunShare Home Node™ 2.0

**What it is:** a cabinetized residential system that softens, polishes, and reuses water with a compact MSSC for greywater and optional thermal/brine R&D.

## Quick Links
- [[Home Node 2.0/Build Spec v1.0]]
- [[Home Node 2.0/Controls & I-O]]
- [[Home Node 2.0/BOM & Vendors]]
- [[Home Node 2.0/Test Plan & Data]]
- [[Home Node 2.0/Safety & Compliance]]

---

### System Flow (Mermaid)
```mermaid
flowchart TD
  Solar((Sunlight)) --> PV[PVT + Solar Panels]
  Grid((Grid Water)) --> Softener[Salt Loop Softener] --> SPMD[Membrane Distillation Unit] --> Potable[Clean Drinking Water]
  Greywater[Greywater] --> MSSC[MSSC Microbial Reactor] --> Irrigation[Compost Tea / Irrigation Water] --> Soil[Soil Enhancement]
  Runoff[Runoff] --> MSSC
  SPMD --> Brine[Brine Recovery Loop]
  Brine --> Softener