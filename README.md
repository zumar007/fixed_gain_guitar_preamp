# Fixed-Gain Guitar Preamp

Single-channel, fixed-gain non-inverting audio preamplifier designed in KiCad 10.0.8 around a TL072 dual JFET-input op-amp. Powered from a dual ±9 V rail with 6.35 mm unbalanced input/output jacks on a 2-layer through-hole PCB.

![PCB 3D Front](docs/pcb_front.png)

## Technical Specifications

| Parameter | Value | Notes |
| --- | --- | --- |
| Active Device | TL072 (DIP-8 socket) | U1A active stage, U1B terminated |
| Supply Voltage | ±9 V DC (dual rail) | J3 3-pin 2.54 mm header (`+9V`, `GND`, `-9V`) |
| Topology | Non-inverting, AC-coupled | Unity DC gain via `C_1` |
| Passband Voltage Gain | 23 V/V (27.2 dB) | Calculated: `1 + R_F1 / R_1` (`220 kΩ / 10 kΩ`) |
| Input Impedance | ~1 MΩ | Set by `R_in1` (`1 MΩ`) |
| Input High-Pass Corner | 1.6 Hz | Calculated: `C_in1 = 100 nF`, `R_in1 = 1 MΩ` |
| Feedback High-Pass Corner | 3.4 Hz | Calculated: `C_1 = 4.7 µF`, `R_1 = 10 kΩ` |
| Audio Connectors | 2× 6.35 mm jack | Neutrik NMJ6HFD2 (`J1` IN, `J2` OUT), tip/sleeve used |
| PCB Dimensions | 79.05 mm × 39.05 mm | 2-layer FR4, 1.6 mm thickness, 35 µm copper |
| Assembly Technology | Through-hole (THT) | 0.2 mm minimum track width and clearance |

## File Structure

- `preamp.kicad_pro` — KiCad project settings and design rules.
- `preamp.kicad_sch` — Schematic source.
- `preamp.kicad_pcb` — 2-layer PCB layout with `B.Cu` ground pour.
- `docs/schematic.pdf` — Exported schematic.
- `docs/preamp.csv` — Bill of Materials (BOM).
- `docs/pcb_front.png` — 3D top-side render.
- `docs/preamp.step` — 3D STEP mechanical model.

Fabrication files (`gerber.zip`) are excluded from version control and intended for GitHub Releases.

## Design and Debug Notes

- **Unused Op-Amp Termination:** `U1B` is wired as a unity-gain voltage follower with its non-inverting input tied to `GND` to prevent floating-input oscillation.
- **Supply Decoupling:** Each rail uses a 47 µF electrolytic bulk capacitor (`C_dis1`, `C_dis2`) paired with a 100 nF ceramic capacitor (`C_taglia1`, `C_taglia2`). `C_dis2` positive terminal connects to `GND` for the `-9V` rail.
- **Output Coupling:** `C_out1` (1 µF electrolytic) blocks output DC; no output pull-down resistor to `GND` is populated on the jack side.
- **Layout & Silkscreen:** Ground plane is poured on `B.Cu`. Board has no dedicated mounting holes. Verify silkscreen clearances around `J3` (`+9V`/`-9V`) and `C_dis2` before fabrication.
- **Verification Status:** Theoretical values are derived from schematic component values. Bench measurements not yet recorded.
