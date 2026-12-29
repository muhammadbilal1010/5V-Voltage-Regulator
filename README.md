# 5V Voltage Regulator Using Zener Diode

**Author:** Muhammad Bilal (FA23-BCE-061)

A regulated **~5 V DC power supply** designed, simulated in Proteus, and built on a hand-etched PCB. A low-voltage AC input is full-wave rectified, filtered, clamped by a 5.6 V zener diode, and buffered by an NPN emitter follower so the load current does not have to flow through the zener.

![Etched PCB front](images/etched-pcb-front.png)

## Overview

| Stage | Implementation | Purpose |
|---|---|---|
| AC input | 20 V peak-to-peak, low-voltage AC | Safe bench input (function generator / isolated source) |
| Rectification | LTKBJ608G bridge rectifier | Full-wave AC → pulsating DC |
| Filtering | 1000 µF, 25 V electrolytic | Smooths the pulsating DC |
| Regulation | 1N4734A zener, 5.6 V, 1 W + 100 Ω series resistor | Clamps the reference node at 5.6 V |
| Current boost | 2N2222 NPN emitter follower | Supplies load current; output ≈ 5.6 − V_BE ≈ 5 V |

```mermaid
flowchart LR
    AC[20 Vpp AC] --> BR[Bridge rectifier<br/>LTKBJ608G]
    BR --> C[Filter capacitor<br/>1000 uF]
    C --> R1[100 ohm<br/>series resistor]
    R1 --> Z[1N4734A zener<br/>5.6 V reference]
    Z --> B[2N2222 base]
    C --> COL[2N2222 collector]
    B --> E[Emitter output<br/>~5 V DC]
    COL --> E
    E --> LOAD[Load]
```

## Circuit simulation

Simulated in Proteus before building. The probes in the screenshot show the filtered rail at **8.30 V**, the zener node at **≈5.71 V**, and the emitter output at **5.04 V** into a 1 kΩ load.

![Proteus circuit simulation](images/proteus-circuit-simulation.png)

## How it works

1. **Rectification** — the bridge conducts on both half-cycles, so the output is full-wave pulsating DC. With a 10 V peak input and two diode drops (≈1.4 V), the rectified peak is ≈8.6 V.
2. **Filtering** — the 1000 µF capacitor charges near the peaks and discharges between them, holding the rail at ≈8.3 V with small ripple.
3. **Zener regulation** — the 100 Ω resistor drops the excess voltage and sets the zener current; the 1N4734A in reverse breakdown holds its cathode at 5.6 V.
4. **Emitter follower** — the zener node drives the 2N2222 base. The emitter follows one base-emitter drop below (≈4.9–5.0 V) while the transistor, not the zener, supplies the load current. Only I_load/β is drawn from the zener node, so regulation stays stiff as the load changes.

Full explanation: [docs/theory.md](docs/theory.md) · Design calculations: [docs/calculations.md](docs/calculations.md) · Bench testing: [docs/testing-and-troubleshooting.md](docs/testing-and-troubleshooting.md)

## Components

| Component | Specification |
|---|---|
| AC input | 20 Vpp AC (function generator or isolated source) |
| Bridge rectifier | LTKBJ608G |
| Filter capacitor | 1000 µF, 25 V |
| Zener diode | 1N4734A (5.6 V, 1 W) |
| NPN transistor | 2N2222 |
| Zener series resistor | 100 Ω |
| Load resistor | 100 Ω – 10 kΩ (1 kΩ in simulation) |

## Key results

| Quantity | Value |
|---|---|
| AC input | 20 Vpp (10 V peak) |
| Rectified peak | ≈8.6 V |
| Filtered DC rail | ≈8.3 V |
| Zener reference | 5.6 V |
| Output voltage | ≈4.9 V calculated, **5.04 V in simulation** (1 kΩ load) |
| Load current @ 1 kΩ | ≈4.9 mA |
| Zener current | ≈26.95 mA |
| Zener dissipation | ≈0.151 W (1 W device — comfortable margin) |
| Series resistor dissipation | ≈0.073 W |

## Designed PCB

The circuit was laid out and etched as a single-sided PCB, with the AC input, output and component labels marked on the board.

| Back (copper side) | Front (component side) |
|---|---|
| ![Etched PCB back](images/etched-pcb-back.png) | ![Etched PCB front](images/etched-pcb-front.png) |

## Limitations and safety

- **Low-voltage AC only — never connect directly to 220 V mains.** This design has no isolation transformer.
- Do not connect very low resistance loads (<4 Ω); excessive current can damage the transistor, zener or series resistor.
- The 2N2222 is a small-signal transistor: for higher load currents use a heatsink and/or a power transistor.
- A larger filter capacitor improves ripple suppression; the zener power rating must match the expected load conditions.
- Output is ≈5 V, not a precision 5.00 V — it tracks the zener voltage minus V_BE, both of which drift slightly with current and temperature.

## Report

Full project report: [report/Voltage-Regulator-Report.pdf](report/Voltage-Regulator-Report.pdf)

Electronic Devices and Circuits (CPE-231), COMSATS University Islamabad.
