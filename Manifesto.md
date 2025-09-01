
# SunShare — A Regenerative Water Manifesto (v1.0)

**Authors:** Justin Bilyeu & Sage (GPT‑5 Thinking)  
**Initiatives:** SunShare Connect™ · Tri‑Source Water Node™ · MSSC (Microbial Sump‑to‑Soil Cultivator)  
**Date:** September 01, 2025, 10:41 AM CDT

---

## Abstract

**Thesis:** Reliable water for people and soils can be delivered with *less energy and less waste* by coupling three modules as one **closed‑loop**, solar‑driven system: (1) **capture/condense** (atmosphere or source intake), (2) **separate/purify** (membrane or electro‑separation), and (3) **enrich/return** (microbial conditioning + nature‑based brine management). We call this the **Tri‑Source Water Node™**. Its differentiator is **biology in the loop**—the **MSSC** turns water treatment into a living process that feeds soils and wetlands instead of landfills and evaporation pits.

The purpose of this manifesto is to fix the architecture, write the governing equations, specify a buildable pilot, and stake a clear, honest claim about what we can prove next.

---

## 1) The Claim in One Line

> **Closed‑loop solar water** is practical today when **membranes** are paired with **microbes**, and **waste brine** is given a *job* in **constructed wetlands/halophyte beds**—measured by energy per cubic meter, recovery rate, nitrate removal, and ion balance, not by hype.

---

## 2) Architecture — The Tri‑Source Node™

```mermaid
flowchart LR
  A[PV / DC Bus] --> P[Pumps / Fans / Controls]
  subgraph Source
    S1[Air (AWG)]:::blk -->|condense| C1[Raw Condensate]
    S2[Surface/Groundwater]:::blk -->|intake| C2[Feed Tank]
  end
  C1 --> M
  C2 --> M
  subgraph Separation
    M[Primary Membrane Train<br/>(RO or RO+EDR)]:::blk -->|Permeate| W[Potable / Process Water]
    M -->|Concentrate| B[Brine Tank]
  end
  subgraph Biology
    W --> MSSC[MSSC Reactor<br/>(aeration + dosing + sensor control)]:::bio --> W2[Enriched Water]
  end
  B --> NBS[Nature‑Based System<br/>(wetland + halophytes + optional MD assist)]:::bio --> R[Recovered salts / biomass]
  style blk fill:#f2f2f2,stroke:#666,stroke-width:1px
  classDef blk fill:#f9fafb,stroke:#999,stroke-width:1px,color:#333;
  classDef bio fill:#eefaf0,stroke:#74a86b,stroke-width:1px,color:#1b4d2b;
```

**Control story:** PV powers pumps/fans; a **process controller** holds setpoints (pressure, flows, DO/ORP/EC/pH). Permeate is **polished/enriched** in MSSC (controlled compost‑tea bleed). Concentrate is **worked**, not dumped—**NBS** parses ions into plant biomass and salts; optional low‑grade thermal (waste heat, solar thermal) assists an **MD** panel if ZLD/MLD is required.

---

## 3) Governing Equations (Parametric, Build‑First)

Below are **symbolic envelopes** you can size. Our rule: *declare variables, don’t hide multipliers.*

### 3.1 Atmospheric Water (AWG, vapor‑compression)

- Saturation pressure (Tetens‑like): \( p_{\mathrm{sat}}(T) \)  
- Vapor partial pressure: \( p_v = \mathrm{RH}\cdot p_{\mathrm{sat}}(T) \)  
- Humidity ratio (ideal): \( w = 0.622 rac{p_v}{p_{\mathrm{atm}}-p_v} \)  
- Condensate rate: \( \dot m_w = \eta_{hx}\,\dot m_{air}\,(w_{\mathrm{in}}-w_{\mathrm{out}}) \)  
- Cooling duty: \( \dot Q_L pprox rac{\dot m_w\,h_{fg}(T)}{arepsilon_{\mathrm{cond}}} \)  
- Electric power: \( P_e pprox \dot Q_L/\mathrm{COP} \)  
- **Specific electric energy:** \( \mathrm{SEC}_{\mathrm{AWG}} pprox rac{P_e}{\dot m_w} \) (kWh/m³)

**Design note:** AWG is **situational** (humid nights, waste heat). Treat it as a *supplement* in inland nodes.

### 3.2 Reverse Osmosis (RO, brackish focus)

- Osmotic pressure (ideal): \( \pi pprox iRT C \) (molality → concentration)  
- Minimum work of separation (conceptual): \( W_{\min} \sim \int_0^R \!\!(\pi_p-\pi_f)\,\mathrm{d}V \)  
- Practical SEC model:  
  \[ \mathrm{SEC}_{\mathrm{RO}} pprox lpha\,(W_{\min}) + eta\,rac{Q_p\,\Delta P}{\eta_{\mathrm{pump}}\eta_{\mathrm{ERD}}} \]  
  with recovery \(R=rac{Q_p}{Q_f}\), and **pad** for pretreatment/controls.

**Rules of thumb (brackish):** \( \mathrm{SEC}\sim 0.5\!-\!1.5 \) kWh/m³ at \(R=75\!-\!85\%\) when pretreatment is sane.

### 3.3 Electrodialysis / EDR (conductivity‑scaled)

- Stack voltage: \( V pprox N_c \left(E_{\mathrm{ion}} + IR
ight) \)  
- Power: \( P=IV \), Product flow \( \dot V_p \) ⇒ \( \mathrm{SEC}_{\mathrm{ED}} = rac{IV}{\dot V_p} \)  
- **Scaling:** energy ~ **linear in TDS** regime; sweet‑spot for **moderately brackish** feeds and **high recovery**.

### 3.4 Membrane Distillation (MD, thermal assist)

- Thermal specific energy: \( \mathrm{STEC} pprox rac{h_{fg}}{\mathrm{GOR}\cdot\eta_{\mathrm{rec}}} \) (kWh\(_	ext{th}\)/m³)  
- Electric parasitics are small; **co‑locate with waste heat** (data centers, gensets, solar thermal).

### 3.5 MSSC (microbial conditioning)

Model nitrate removal by Monod kinetics with oxygen control:

\[
\begin{aligned}
\frac{\mathrm{d}S}{\mathrm{d}t} &= -\mu_{\max}\,\frac{S}{K_s+S}\,X/Y \\
\frac{\mathrm{d}X}{\mathrm{d}t} &= (\mu_{\max}\,\frac{S}{K_s+S}-k_d)\,X \\
\frac{\mathrm{d}\mathrm{DO}}{\mathrm{d}t} &\approx \text{aeration} - \text{oxygen demand}(X,S)
\end{aligned}
\]

Maintain **DO, ORP, EC, pH** within bands; dose compost‑tea/trace C for bio‑availability, not sludge growth.

### 3.6 NBS (wetland/halophyte brine polishing)

Ion balance (per species \(j\)) over residence time \(	au\):

\[
V\frac{\mathrm{d}c_j}{\mathrm{d}t} = Q_{in}c_{j,in} - Q_{out}c_{j,out} - U_j(\mathrm{biota}) - P_j(\mathrm{precip})
\]

Measure \( \Delta \mathrm{EC} \), **plant mass**, and **precipitates** (e.g., \( \mathrm{CaSO_4} \), \( \mathrm{NaCl} \)).

---

## 4) What Makes SunShare Different

1. **Biology is not an afterthought.** MSSC makes “polish & enrich” measurable (nitrate, CFU/16S, ORP windows).  
2. **Brine has a job.** NBS converts concentrate from a liability into **biomass + salts** with a monitoring plan.  
3. **Solar‑native controls.** Low‑power sensors, ERDs, and sane setpoints beat “heroic” claims.  
4. **Evidence over adjectives.** Our success is three plots: **SEC vs. recovery**, **nitrate/EC drop across MSSC**, **brine EC decline across NBS**.

---

## 5) Minimum‑Regret Pilot (build now)

**Scale:** 5–20 L/h product. **Footprint:** 2× rolling carts + 1–2 m² wetland tray.  

**BOM (indicative):**
- RO skid (or ED stack) with ERD/pump, 5 µm + carbon pretreatment
- 20–40 L feed/product tanks, flow/pressure/EC sensors
- MSSC reactor (10–20 L) with air pump, stone diffusers, dosing ports
- Wetland tray with gravel/media and halophyte starts; optional MD panel (A4‑size) for trials
- Controller: small PLC or industrial SBC; logging to SD + Modbus adapters

**Protocol (3 weeks):**
- **Week 1:** Baseline RO/ED at \(R=80\%\): record SEC, TDS in/out.  
- **Week 2:** Insert **MSSC** on permeate: log nitrate, DO, ORP, CFU/16S snapshots.  
- **Week 3:** Route brine to **NBS**: measure EC/ions, plant mass, precipitates; test small MD assist.

**Publishables:** datasheets, wiring, PFD, raw logs (CSV), and 3 clean charts.

---

## 6) Where It Deploys First

- **HomeNode™ (inland):** brackish well → RO(80–85%) → MSSC polish → wetland bed behind garage.  
- **Airfield Node (Texas):** hangar roofs → PV → brackish polish for wash water; wetlands as landscape.  
- **Data‑center edge:** RO for cooling makeup; waste heat → MD; NBS buffers discharge; PR jackpot.

---

## 7) Risks We Name (and retire)

- **Brine realism:** Regulators care about **ions & pathogens**. We will measure both and publish.  
- **Bio‑fouling:** Pretreatment + anti‑scalant + periodic clean‑in‑place; MSSC is off the high‑pressure loop.  
- **AWG expectations:** Treated as *supplemental*. Inland performance is weather‑bound.

---

## 8) IP & Openness

- **MSSC**: method + control stack are documented and timestamped; we will open the **test protocol** and keep select **control logic** as trade secrets until field‑proven.  
- **Tri‑Source**: name and integration narrative are open for community build, with attribution.  
- **DATA wins.** Publishing pilot data outruns copycats and attracts partners.

---

## 9) What We’ll Show the World Next (90‑day arc)

1. **Bench pilot live page** with rolling plots and downloadable logs.  
2. **One‑pager results**: three charts + photo of wetland tray.  
3. **Call for sites**: airports, ranches, data‑adjacent facilities.

---

## 10) Mathematical Appendix (variable map)

- \(T\) [K], \(p_{\mathrm{sat}}\) [Pa], \(w\) [kg/kg‑dry‑air], \(h_{fg}\) [kJ/kg], \(\eta_{hx}\), \(\mathrm{COP}\)  
- \(C\) [mol/L], \(i\), \(R\) (recovery), \(\eta_{\mathrm{pump}}, \eta_{\mathrm{ERD}}\)  
- MSSC: \(S\) nitrate [mg/L], \(X\) biomass [mg/L], \(K_s\) [mg/L], \(\mu_{\max}\) [1/d], \(k_d\) [1/d]  
- NBS: \(c_j\) [mg/L], \(U_j\) uptake [mg/d], \(P_j\) precipitation [mg/d]

---

## Closing — The Resonant Check

**Clarity:** A single stack (capture → separate → enrich → return) and three plots to prove it.  
**Coherence:** Solar power, membranes, microbes, and wetlands are not rivals; they are *roles* in one play.  
**Deployment:** A two‑cart bench rig, a one‑page spec, and a field wetland tray are enough to convince any serious partner.

**Invitation:** If you can measure with us, *you* are SunShare.
