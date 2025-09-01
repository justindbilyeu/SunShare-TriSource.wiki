---

# 2) Subpage: Controls & I-O

**Page title:** `Home Node 2.0/Controls & I-O`  
**Paste:**

```markdown
[[SunShare Home Node™ 2.0]] • [[Home Node 2.0/Build Spec v1.0]] • [[Home Node 2.0/BOM & Vendors]] • [[Home Node 2.0/Test Plan & Data]] • [[Home Node 2.0/Safety & Compliance]]

# Controls & I-O (v0.1)

## Power & Safety
- 120 VAC to pumps via relays; **GFCI** required.
- 24 VDC supply for sensors/valves; leak tray float (LSH-001) **kills main relay**.
- Backflow preventer on city tie-in.

## I-O Map
| Tag | Type | Signal | Range | Interface | Notes |
|---|---|---|---|---|---|
| LIT-001 | Level | Brine tank level | 0–100% | 4–20 mA | Leak tray interlock via LSH-001 |
| LSH-001 | Level Switch | Leak tray float | — | Dry contact (DI) | NC preferred; latches FaultSafe |
| FIT-001 | Flow | Feed flow (inlet) | 0–10 LPM | 4–20 mA | Turbine or mag |
| FIT-002 | Flow | RO permeate flow | 0–5 LPM | 4–20 mA | Downstream of RO |
| AIT-EC-IN | EC | EC inlet | 0.2–10 mS/cm | Modbus RTU | Inline conductivity |
| AIT-EC-OUT | EC | EC outlet (MSSC) | 50–2000 µS/cm | Modbus RTU | Post-MSSC |
| AIT-pH | pH | Process pH | 0–14 pH | 4–20 mA | Temp comp |
| AIT-ORP | ORP | Ox-Red potential | −500–+500 mV | 4–20 mA | — |
| AIT-DO | DO | Dissolved O₂ | 0–20 mg/L | 4–20 mA | Optical ok |
| AIT-NO3 | Nitrate | NO₃-N | 0–50 mg/L | Lab/probe | Grab acceptable |
| PMP-RO | Pump | RO HP pump | 120 VAC | Relay DO | Use starter/SSR as needed |
| PMP-AIR | Pump | MSSC air pump | 120 VAC | Relay DO | Duty-cycle for ORP/DO windows |
| VLV-IN | Valve | Inlet isolation | — | 24 VDC (DO) | NC |
| VLV-BR | Valve | Brine draw | — | 24 VDC (DO) | With softener head |
| VLV-IRR | Valve | Irrigation outlet | — | 24 VDC (DO) | Subsurface only |
| HX-HTR | Coil | Thermal assist | — | 24 VDC (DO) | Prime tier |
| MD-PMP | Pump | MD circulation | — | 24 VDC (DO) | Prime tier |

**Download:** Wiring/I-O CSV — [HomeNode2_wiring_io_map.csv](sandbox:/mnt/data/HomeNode2_Subpages/HomeNode2_wiring_io_map.csv?_chatgptios_conversationID=68b5bc2e-1dc8-8325-996b-6682c08efa3a&_chatgptios_messageID=6686791a-f1c6-4cf4-b185-dc9444f56595)

## State Machine
(See diagram on Build Spec page.)