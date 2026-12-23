# Design Calculations

Worked for the simulated circuit: 20 Vpp AC input, 1 kΩ load.

## Input and rectification

```
AC input                 = 20 V peak-to-peak
V_peak                   = 20 / 2 = 10 V
V_rectified (peak)       = 10 − 1.4 = 8.6 V      (two diode drops)
V_filtered (simulated)   ≈ 8.3 V
```

## Zener branch

```
V_R1        = 8.3 − 5.6 = 2.7 V
I_R1        = 2.7 / 100 Ω = 27 mA
```

## Output and load

```
V_out       ≈ 5.6 − 0.7 = 4.9 V        (simulation probe: 5.04 V)
I_load      = 4.9 / 1000 Ω = 4.9 mA
I_B         ≈ I_load / β = 4.9 mA / 100 = 0.049 mA
I_zener     = I_R1 − I_B = 27 − 0.049 ≈ 26.95 mA
```

Almost all of the R1 current flows in the zener, not the base — this is exactly why the emitter follower keeps regulation stiff: load changes are divided by β before they reach the reference node.

## Power dissipation

```
P_zener     = 5.6 V × 26.95 mA ≈ 0.151 W     (1 W rated device)
P_R1        = (27 mA)² × 100 Ω ≈ 0.073 W     (standard 0.25 W resistor is fine)
```

Both devices run well within their ratings at this operating point, leaving margin for input variation.
