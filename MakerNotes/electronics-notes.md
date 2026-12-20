---
title: "Electronics Notes"
description: "What I'm learning in my 12-week electronics course, with calculators."
---

# Electronics Notes

My notes from a 12-week electronics course, written as I go. Each topic has the key formula, a worked example, and a calculator you can use right here.

> Safety: everything here stays at 12 V or below. No mains.

**Contents**
- [Week 1: Fundamentals](#week-1-fundamentals)
- [Week 2: Capacitors and RC](#week-2-capacitors-and-rc)
- [Calculators](#calculators)

---

## Week 1: Fundamentals

### 1. Voltage, current, resistance

- **Voltage (V)** is a height difference. It is always measured *between two points*.
- **Current (I)** is the flow, in amps (A). 1 mA = 0.001 A.
- **Resistance (R)** is how hard it is for current to flow, in ohms (Ω).

Think of water pipes: voltage is the height of the tank, current is the flow, a resistor is a narrow part of the pipe.

```
   [ TANK ]  <- high = more voltage
      |
      |  flow = current
      |
   ==|==     <- narrow pipe = resistor
      |
   ground
```

**Ohm's law**

```
V = I × R      I = V / R      R = V / I
```

Example: 5 V across 1 kΩ → I = 5 / 1000 = **5 mA**.

Power in a resistor: `P = V × I` (or `I² × R`). Pick a resistor rated above this.

Notes:
- Ohm's law does not work for an LED on its own. An LED has a fixed voltage drop, not a fixed resistance.
- A wire has almost zero resistance. A wire straight across a supply = short circuit = huge current.
- A battery has some internal resistance, which is why its voltage sags under load.

### 2. LED resistor

An LED needs a resistor to limit current. The resistor gets whatever voltage the LED doesn't use.

```
R = (Vsupply − Vled) / Iled
```

```
 +Vs ──[ R ]──►|── GND
              LED
```

| LED colour | Typical drop |
|---|---|
| Red | ~2.0 V |
| Green / yellow | ~2.1 V |
| Blue / white | ~3.0 V |

Example: 9 V, red LED, 10 mA → R = (9 − 2) / 0.010 = 700 Ω → use **820 Ω** (round *up* to the next standard value).

Example: 5 V, red LED, 10 mA → 300 Ω → use **330 Ω**.

Mistakes to avoid:
- Forgetting the LED drop (9 V / 470 Ω = 19 mA is wrong; real answer is (9−2)/470 ≈ 15 mA).
- Too small a resistor: LED and resistor both overheat.
- LEDs in parallel each need their own resistor.

### 3. Series and parallel

**Series** (one path): same current through every part, voltages add up.

```
R_total = R1 + R2 + ...
```

**Parallel** (several paths): same voltage across every part, currents add up.

```
1 / R_total = 1/R1 + 1/R2 + ...       Two resistors: R1×R2 / (R1+R2)
```

In parallel, the total is always smaller than the smallest resistor.

```
 SERIES                         PARALLEL
 +V ──[R1]──[R2]── GND          +V ──┬──[R1]──┬── GND
 same current through both           └──[R2]──┘
 voltages add                   same voltage on both, currents add
```

Where parallel shows up: I²C pull-ups. I²C lines are open-drain, so they need pull-up resistors (usually 4.7 kΩ). If several modules each have their own pull-ups, those pull-ups are in parallel and the total gets smaller.

### 4. Voltage divider

Two resistors in series split the voltage. The bigger resistor takes the bigger share.

```
Vout = Vin × R2 / (R1 + R2)
```

```
 Vin ──[ R1 ]──┬── Vout
               │
             [ R2 ]
               │
              GND
```

Example: 9 V, R1 = 22 kΩ, R2 = 10 kΩ → 9 × 10/32 = **2.81 V**. At 7 V in → 2.19 V. (Good for a battery-low check on an ESP32 ADC.)

Extremes that help it make sense:
- R2 is a wire (0 Ω) → Vout = 0 V.
- R2 is open (infinite) → Vout = Vin.

**Loading.** Anything connected to Vout is another path to ground, in parallel with R2. That pulls Vout down.

Example: 9 V, 1k / 1k → 4.5 V unloaded. Add a 1k load → R2 becomes 500 Ω → Vout = **3 V**.

**10× rule:** keep the load at least 10× bigger than R2 and the error stays small. An ESP32 ADC input is very high resistance, so it barely loads a divider.

### 5. Multimeter

```
 VOLTAGE (across)               CURRENT (in series)
 +V ──┬──[ R ]──┬── GND         +V ──[ METER ]──[ R ]── GND
      └─(METER)─┘                     break the circuit, meter fills the gap
```

| Measure | How |
|---|---|
| Voltage | Across the part (in parallel). Red lead in V socket. |
| Current | In series, break the circuit. Red lead in mA/A socket. |
| Resistance | Power off, part out of circuit if possible. |

The big mistake: red lead left in the mA socket, then measuring voltage across a supply. The meter becomes a short and blows its internal fuse.

Example: 6.8 V across 1 kΩ → 6.8 mA.

### 6. Week 1 project

**A. Dimmable LED.** 9 V → 470 Ω → 10 kΩ pot → red LED.
- Pot at 0: (9−2)/470 ≈ **15 mA** (bright).
- Pot at max: (9−2)/10 470 ≈ **0.67 mA** (dim).
- The 470 Ω is there so the LED is safe when the pot is at zero.

**B. Battery-low divider.** 22 kΩ / 10 kΩ on a 9 V battery → 2.81 V full, 2.19 V when it drops to 7 V. Read with an ADC.

---

## Week 2: Capacitors and RC

### 1. Capacitors

A capacitor stores charge, like a small tank. Unit: farads (F).

| Unit | Value |
|---|---|
| 1 µF | 1000 nF |
| 1 nF | 1000 pF |
| 0.1 µF | **100 nF** (also written 104) |

When a capacitor is fully charged:
- Voltage across the capacitor = supply voltage.
- Current stops, so voltage across the series resistor = 0.

```
 +V ──[ R ]──┬──        Charging: current flows in, cap voltage rises
             │
           ═══  C        Full:     cap V = supply, current = 0
             │
            GND
```

Types: ceramic (small, no polarity, fast), electrolytic (big values, has polarity, check the stripe).

### 2. RC time constant

A resistor and capacitor together set how fast the cap charges.

```
τ = R × C        (seconds, with ohms and farads)
```

- After 1 τ: ~63% charged.
- After **5 τ**: basically full (~99%).

Example: 10 kΩ × 100 µF = **1 s**, full after ~5 s.
Example: 1 kΩ × 10 µF = 10 ms, which is a fast blink/fade.

Bigger R or bigger C = slower.

```
 V
 100% ┤                  ___________
  99% ┤             ____/
  63% ┤      ___/
      ┤    /
      ┤  /
   0% ┼/────┬────┬────┬────┬────┬──── time
           1τ   2τ   3τ   4τ   5τ
```

### 3. Decoupling capacitors

A chip like the ESP32 draws sudden bursts of current (e.g. Wi-Fi). The supply wires can't react fast enough (wire inductance), so the voltage dips. A capacitor right next to the chip supplies that burst instantly.

```
ΔV = I × t / C
```

Example: 300 mA burst for 10 µs from a 10 µF cap → 0.3 × 0.00001 / 0.00001 = **0.3 V** dip.

```
 3V3 supply ~~~~ long wire (slow) ~~~~┬──────┬──── ESP32 VCC
                                      │      │
                                    10µF   100nF   <- right at the pin
                                      │      │
 GND ─────────────────────────────────┴──────┴──── ESP32 GND
```

Standard setup at every chip power pin:
- **100 nF** ceramic, as close to the pin as possible (fast, small, low inductance).
- **10 µF** nearby for bigger, slower dips.

Missing caps don't burn anything. The voltage sags, and the chip **brownout-resets** at random. Motors and audio modules (DFPlayer etc.) need their own bulk caps too.

### 4. RC low-pass filter

An RC filter lets slow signals through and blocks fast ones.

```
fc = 1 / (2π × R × C)
```

```
 In ──[ R ]──┬── Out
             │
           [ C ]
             │
            GND
```

- Below fc: passes through.
- Above fc: gets smaller.

```
 gain
 100% ┤‾‾‾‾‾‾‾‾‾‾\
      │           \
      │            \_
      │              \__
   0% ┼───────────┬──────‾‾─── frequency
                  fc
      passes here | blocked here
```

Example: 10 kΩ, 100 nF → fc = **159 Hz**.
Example: 1 kΩ, 1 µF → also 159 Hz.

**PWM to DC:** set fc about **10× below** the PWM frequency. 10 kΩ / 100 nF on 100 Hz PWM does *not* smooth it (100 Hz is below 159 Hz, so it passes). 10 kΩ / 10 µF gives fc ≈ 1.6 Hz → smooth DC.

Uses: PWM → DC, cleaning ADC noise, button debounce, audio, quieter power rails.

---

## Calculators

Specs for the tools to build on the site. Each lists inputs, the formula, outputs and a test example.

### 1. Ohm's law
- **Inputs:** any two of V (volts), I (mA), R (Ω)
- **Formula:** `V = I × R`, `I = V / R`, `R = V / I`, power `P = V × I`
- **Outputs:** the missing value + power
- **Test:** V = 5, R = 1000 → I = 5 mA, P = 25 mW

### 2. LED resistor
- **Inputs:** supply V, LED drop V (default 2), LED current mA (default 10)
- **Formula:** `R = (Vs − Vled) / I`, then round **up** to the next standard (E12) value; real current `= (Vs − Vled) / R_std`; resistor power `= (Vs − Vled) × I_real`
- **Outputs:** exact R, standard R, real current, resistor power
- **Check:** warn if supply ≤ LED drop
- **Test:** 9 V, 2 V, 10 mA → 700 Ω → use 820 Ω → 8.5 mA, 60 mW

### 3. Series / parallel
- **Inputs:** list of resistor values (Ω)
- **Formula:** series `R1 + R2 + …`; parallel `1 / (1/R1 + 1/R2 + …)`
- **Outputs:** series total, parallel total
- **Test:** 1k, 1k → series 2 kΩ, parallel 500 Ω

### 4. Voltage divider (with load)
- **Inputs:** Vin, R1, R2, load R (optional)
- **Formula:** `Vout = Vin × R2 / (R1 + R2)`; with load, replace R2 by `R2 × RL / (R2 + RL)`
- **Outputs:** unloaded Vout, loaded Vout, divider current `Vin / (R1 + R2)`
- **Check:** warn if load < 10 × R2
- **Test:** 9 V, 22k / 10k → 2.81 V. 9 V, 1k / 1k + 1k load → 3 V

### 5. RC time constant
- **Inputs:** R (Ω), C (µF)
- **Formula:** `τ = R × C` (C in farads), full charge ≈ `5τ`
- **Outputs:** τ (63%), time to full
- **Test:** 10k, 100 µF → τ = 1 s, full ≈ 5 s

### 6. Decoupling cap dip
- **Inputs:** burst current (mA), burst time (µs), capacitor (µF)
- **Formula:** `ΔV = I × t / C`
- **Outputs:** voltage dip
- **Test:** 300 mA, 10 µs, 10 µF → 0.3 V

### 7. RC low-pass cutoff
- **Inputs:** R (Ω), C (nF), PWM frequency (optional)
- **Formula:** `fc = 1 / (2π × R × C)`
- **Outputs:** fc, plus PWM verdict: PWM ≥ 10 × fc → smooth DC; fc < PWM < 10 × fc → some ripple; PWM ≤ fc → not filtered
- **Test:** 10k, 100 nF → 159 Hz. With 100 Hz PWM → not filtered

### 8. Capacitor units
- **Inputs:** value + unit (µF / nF / pF)
- **Formula:** 1 µF = 1000 nF = 1 000 000 pF
- **Outputs:** value in all three units
- **Test:** 0.1 µF → 100 nF → 100 000 pF
