# Theory — 5V Voltage Regulator Using Zener Diode

## 1. AC to DC conversion (bridge rectifier)

A bridge rectifier uses four diodes arranged so that current flows through the load in the same direction on both half-cycles of the AC input. The output is full-wave pulsating DC at twice the input frequency. Two diodes conduct at a time, so the peak output is reduced by two diode drops:

```
V_rectified_peak ≈ V_peak − 2 × 0.7 V
```

## 2. Filtering

A large electrolytic capacitor across the rectified output charges up near each peak and supplies the load while the rectified voltage dips. The result is a DC rail with a small ripple superimposed. A larger capacitance (or smaller load current) means less ripple:

```
ΔV_ripple ≈ I_load / (2 × f × C)      (full-wave)
```

## 3. Zener voltage regulation

A zener diode operated in reverse breakdown holds an almost constant voltage across itself over a wide current range. With a series resistor to drop the excess rail voltage and limit current, the zener node becomes a fixed reference:

```
I_R1 = (V_rail − V_zener) / R1
```

The zener must stay in breakdown at all times, so R1 is chosen so that enough current remains for the zener even at maximum load demand on the reference node, while zener dissipation `P = V_zener × I_zener` stays within its rating.

## 4. Emitter follower (common collector) current boost

Connecting the load directly to the zener would steal current from the zener and spoil regulation. Instead the zener drives the base of an NPN transistor whose collector sits on the unregulated rail and whose emitter drives the load:

- Voltage gain ≈ 1: `V_out ≈ V_zener − V_BE` (≈5.6 − 0.7 = 4.9 V)
- Current gain ≈ β: the reference node only supplies `I_B = I_load / β`
- High input impedance, low output impedance — the output stays close to 5 V as the load changes

Choosing a 5.6 V zener is deliberate: after the ≈0.6–0.7 V base-emitter drop, the emitter sits at ≈5 V.

## Why this topology

It is a classic discrete linear regulator: simple, cheap, and easy to analyse stage by stage. The trade-offs are efficiency (the excess voltage is dropped as heat in R1 and the transistor) and precision (output depends on the zener voltage and V_BE), which is why integrated regulators such as the 7805 exist — but building it discretely shows exactly what those ICs do internally.
