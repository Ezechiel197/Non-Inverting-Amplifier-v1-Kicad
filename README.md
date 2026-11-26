# Non-Inverting Amplifier v1 (`Platin_Design`)

A dual-channel non-inverting operational amplifier circuit on a two-layer PCB, designed in **KiCad 10.0** (`pcbnew`). The board is intended for a symmetrical power supply ($\pm 5\,\text{V}$ / $\text{GND}$) with through-hole pin headers for inputs and outputs.

## Overview & Hardware Specifications

- **Tooling:** KiCad 10.0 (`Platin_Design.kicad_pro`, `Platin_Design.kicad_pcb`, `Platin_Design.kicad_sch`)
- **Stackup:** 2-layer PCB (`F.Cu` and `B.Cu`) with `1.6 mm` board thickness and `GND` copper pours (`zones`) on top and bottom
- **Main IC (`U1`):** `NE5532` (Dual Low-Noise Operational Amplifier) in an `MSOP-8` (`3x3mm`, `0.65 mm` pitch) package
- **Passive SMD Components:** Resistors and capacitors in `0805` (`2012 Metric`, hand-solder) footprints
- **Connectors:** Horizontal THT pin headers on a `2.54 mm` pitch (`J1`, `J2`, `J3`)
- **Mechanical Mounting:** Four `M4` mounting holes (`MountingHole_4.3mm_M4`, `4.3 mm` drill) at the corners
- **Default Trace Width:** `0.2 mm` (`min_track_width: 0.2 mm`, `min_copper_edge_clearance: 0.5 mm`)

## Interfaces & Pinout

| Reference | Type | Nets / Signals | Description |
| :--- | :--- | :--- | :--- |
| `J1` | PinHeader 1×2 (2.54 mm) | `+5V`, `-5V` | Symmetrical power supply (`Power`, labeled `+Bat` / `-Bat`) |
| `J2` | PinHeader 1×3 (2.54 mm) | `IN2`, `GND`, `IN1` | Signal inputs (`INPUT`) for Channel A and Channel B |
| `J3` | PinHeader 1×3 (2.54 mm) | `OUT1`, `GND`, `OUT2` | Signal outputs (`OUTPUT`) for Channel A and Channel B |

## Bill of Materials (BOM)

| Reference | Component / Value | Footprint | Notes / Nets |
| :--- | :--- | :--- | :--- |
| `U1` | `NE5532` | `Package_SO:MSOP-8_3x3mm_P0.65mm` | Dual op-amp (`+5V`, `-5V`, `OUT1`, `OUT2`) |
| `R1` | `1k` | `Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder` | Nets: `Net-(U1A--)`, `OUT1` |
| `R2` | `1k` | `Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder` | Nets: `GND`, `Net-(U1A--)` |
| `R3` | `1k` | `Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder` | Nets: `IN1`, `Net-(U1A-+)` |
| `R4` | `1k` | `Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder` | Nets: `IN2`, `Net-(U1B-+)` |
| `R5` | `1k` | `Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder` | Nets: `GND`, `Net-(U1B--)` |
| `R6` | `1k` | `Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder` | Nets: `Net-(U1B--)`, `OUT2` |
| `R7` | `1k` | `Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder` | Nets: `GND`, `+5V` |
| `R8` | `1k` | `Resistor_SMD:R_0805_2012Metric_Pad1.20x1.40mm_HandSolder` | Nets: `-5V`, `GND` |
| `C1` | `C_Small` *(add value)* | `Capacitor_SMD:C_0805_2012Metric_Pad1.18x1.45mm_HandSolder` | Decoupling between `+5V` and `GND` |
| `C2` | `C_Small` *(add value)* | `Capacitor_SMD:C_0805_2012Metric_Pad1.18x1.45mm_HandSolder` | Decoupling between `-5V` and `GND` |
| `J1` | `Conn_01x02_Pin` | `Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Horizontal` | Power (`+5V`, `-5V`) |
| `J2` | `IN` | `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Horizontal` | Inputs (`IN2`, `GND`, `IN1`) |
| `J3` | `OUT` | `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Horizontal` | Outputs (`OUT1`, `GND`, `OUT2`) |
| `REF**` (×4) | `MountingHole_4.3mm_M4` | `MountingHole:MountingHole_4.3mm_M4` | Do not populate / excluded from BOM (`4.3 mm` drill) |

## Project Structure

```text
├── Platin_Design.kicad_pro   # KiCad project and DRC/ERC configuration
├── Platin_Design.kicad_sch   # Schematic
├── Platin_Design.kicad_pcb   # PCB layout
├── Platin_Design.kicad_prl   # Local editor view / project settings
└── Gerber_Platine/           # Output folder for Gerber files (per plot setup)
```

---

## Author
Ezechiel Tonkeme

---

## Picture
<img width="1179" height="653" alt="image" src="https://github.com/user-attachments/assets/0b7fa169-9c19-4fe2-985a-29bdecd5599e" />
<img width="879" height="477" alt="image" src="https://github.com/user-attachments/assets/b8eb6080-f05a-4575-ac30-87993e0f985a" />

