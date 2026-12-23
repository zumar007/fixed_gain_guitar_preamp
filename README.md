# Fixed-Gain Guitar Preamp

Single-channel, fixed-gain non-inverting audio preamplifier designed in KiCad 10.0.8 around a TL072 dual JFET-input op-amp. Powered from a dual ±9 V rail with 6.35 mm unbalanced input/output jacks on a 2-layer through-hole PCB.

![PCB 3D Front](docs/pcb_front.png)

## Schematic

![Schematic](docs/schematic.svg)

## Hardware Prototype (Rev 1.0)

![Fabricated and assembled Rev 1.0 PCB](docs/pcb_assembled_rev1.jpg)

*Rev 1.0 fabricated by JLCPCB and hand-assembled. Rev 1.1 standardizes reference designators to English numbering and refines silkscreen clearances.*

## Technical Specifications

| Parameter | Value | Notes |
| --- | --- | --- |
| Active Device | TL072 (DIP-8 socket) | U1A active stage, U1B terminated |
| Supply Voltage | ±9 V DC (dual rail) | J3 3-pin 2.54 mm header (`+9V`, `GND`, `-9V`) |
| Topology | Non-inverting, AC-coupled | Unity DC gain via `C2` |
| Passband Voltage Gain | 23 V/V (27.2 dB) | Calculated: `1 + R3 / R2` (`220 kΩ / 10 kΩ`) |
| Input Impedance | ~1 MΩ | Set by `R1` (`1 MΩ`), with `R4` (`1 kΩ`) input series resistor |
| Input High-Pass Corner | 1.6 Hz | Calculated: `C1 = 100 nF`, `R1 = 1 MΩ` |
| Feedback High-Pass Corner | 3.4 Hz | Calculated: `C2 = 4.7 µF`, `R2 = 10 kΩ` |
| Audio Connectors | 2× 6.35 mm jack | Neutrik NMJ6HFD2 (`J1` IN, `J2` OUT), tip/sleeve used |
| PCB Dimensions | 79.05 mm × 39.05 mm | 2-layer FR4, 1.6 mm thickness, 35 µm copper |
| Assembly Technology | Through-hole (THT) | 0.2 mm minimum track width and clearance |

## File Structure

- `preamp.kicad_pro` — KiCad project settings and design rules.
- `preamp.kicad_sch` — Schematic source.
- `preamp.kicad_pcb` — 2-layer PCB layout with `B.Cu` ground pour.
- `3dmodels/` — Custom 3D STEP models (`nmj6hfd2.stp` for `J1`/`J2`).
- `docs/schematic.svg` — Exported schematic (vector SVG).
- `docs/schematic.pdf` — Exported schematic (PDF).
- `docs/preamp.csv` — Bill of Materials (BOM).
- `docs/pcb_front.png` — 3D top-side render.
- `docs/pcb_assembled_rev1.jpg` — Fabricated and hand-assembled Rev 1.0 prototype photo.
- `docs/preamp.step` — 3D STEP mechanical model.

Fabrication files (`gerber.zip`) are excluded from version control and intended for GitHub Releases.

## Design and Debug Notes

- **Unused Op-Amp Termination:** `U1B` is wired as a unity-gain voltage follower with its non-inverting input tied to `GND` to prevent floating-input oscillation.
- **Supply Decoupling:** Each rail uses a 47 µF electrolytic bulk capacitor (`C4` for `+9V`, `C6` for `-9V`) paired with a 100 nF ceramic capacitor (`C5` for `+9V`, `C7` for `-9V`). `C6` positive terminal connects to `GND` for the `-9V` rail.
- **Output Coupling:** `C3` (1 µF electrolytic) blocks output DC; no output pull-down resistor to `GND` is populated on the jack side.
- **Layout & Silkscreen:** Ground plane is poured on `B.Cu`. Board has no dedicated mounting holes.
- **Verification Status:** Rev 1.0 fabricated by JLCPCB and hand-assembled. Theoretical values are derived from schematic component values; bench measurements not yet recorded.
