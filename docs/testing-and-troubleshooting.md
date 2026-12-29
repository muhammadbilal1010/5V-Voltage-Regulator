# Bench testing and troubleshooting

A stage-by-stage check for this regulator, using the same test points as the
Proteus simulation in the [README](../README.md). Work from the input forwards:
each stage should be right before you blame the next one.

> **Low-voltage AC only.** The input is 20 V peak-to-peak from a function
> generator or another isolated low-voltage source. Never connect this board
> directly to mains — there is no isolation transformer.

## Expected readings

With a 20 Vpp AC input and a 1 kΩ load, the simulation showed:

| Test point | Expected | What it proves |
|---|---|---|
| Filtered rail (capacitor + terminal, to ground) | ≈8.3 V DC | Bridge and 1000 µF filter are working |
| Zener node (1N4734A cathode / 2N2222 base) | ≈5.6–5.7 V DC | Zener is in reverse breakdown and regulating |
| Emitter output (across the load) | ≈4.9–5.04 V DC | Emitter follower is passing the reference, minus V_BE |

Small differences are normal: the output tracks the zener voltage minus the
transistor's base-emitter drop, and both move slightly with current and
temperature. This is an ≈5 V supply, not a precision 5.00 V reference.

## Test sequence

1. **Power off, inspect first.** Check the electrolytic capacitor polarity,
   the zener orientation (cathode towards the 100 Ω resistor), the 2N2222
   pinout, and for solder bridges on the etched tracks.
2. **Measure the filtered rail.** If it is far below ≈8.3 V, the fault is in
   the bridge, the filter capacitor, or the AC input level — not the
   regulator stage.
3. **Measure the zener node.** It should sit at ≈5.6 V even with no load
   connected. If it follows the filtered rail instead, the zener is open,
   reversed, or not actually in breakdown.
4. **Measure the output, then load it.** Start with 1 kΩ (≈4.9 mA). The
   output should stay near 5 V; only I_load/β is drawn from the zener node,
   so regulation should stay stiff as the load changes within the 2N2222's
   comfortable current range.

## Common symptoms

| Symptom | Likely causes to check |
|---|---|
| Output ≈0 V, filtered rail normal | 2N2222 pinout or a failed transistor; open emitter track; shorted load |
| Output follows the unregulated rail | Zener open/reversed, or 100 Ω series resistor shorted — the base is no longer clamped |
| Output well below 5 V under load | Load current beyond what the small-signal 2N2222 can supply; transistor overheating; zener current starved because the filtered rail has sagged |
| Large ripple on the output | Filter capacitor dried out, wrong value, or reversed; input frequency/level not as designed |
| Zener or 100 Ω resistor hot | Excess current through the reference branch — recheck the filtered rail voltage and the resistor value (design dissipation is ≈0.15 W in the 1 W zener and ≈0.07 W in the resistor) |
| Output drifts as it warms up | Expected to a small degree: V_BE falls with temperature, so the output rises slightly |

## Load limits

- Do not connect very low resistance loads (<4 Ω); excessive current can
  damage the transistor, zener, or series resistor.
- The 2N2222 is a small-signal device. For higher load currents, use a
  heatsink and/or a power transistor rather than pushing this stage harder.
- A larger filter capacitor improves ripple suppression, but the zener power
  rating must still match the expected load conditions.

See [theory.md](theory.md) for how each stage works and
[calculations.md](calculations.md) for the design numbers behind the
readings above.
