# Analog MOSFET LED Dimmer & Custom Desk Backlight (12V)

![Analog](https://img.shields.io/badge/Analog-1E90FF?style=for-the-badge)
![v2.0](https://img.shields.io/badge/v2.0-1E90FF?style=for-the-badge)
![12V 3.5A](https://img.shields.io/badge/12V_3.5A-1E90FF?style=for-the-badge)
![IRFZ44N](https://img.shields.io/badge/IRFZ44N-1E90FF?style=for-the-badge)
![2N7000](https://img.shields.io/badge/2N7000-1E90FF?style=for-the-badge)
![Two Channels](https://img.shields.io/badge/Two_Channels-1E90FF?style=for-the-badge)
![No Microcontroller](https://img.shields.io/badge/No_Microcontroller-1E90FF?style=for-the-badge)
![DIY](https://img.shields.io/badge/DIY-1E90FF?style=for-the-badge)

A DIY analog brightness controller and custom LED ambient lighting setup for behind-the-monitor bias lighting and an under-desk glow. Brightness is controlled with **MOSFETs** and **10kΩ potentiometers**, with no microcontroller and no PWM.

The project has two versions, both documented below:

- **[v1.0](#v10-original-build):** USB powered, one channel, one IRFZ44N.
- **[v2.0](#v20-current):** dedicated 12V 3.5A supply, two independent channels (IRFZ44N + 2N7000).
- **[v1 vs v2 comparison](#v1-vs-v2-comparison)**

<img src="assets/IMG20261220211055.jpg" alt="Desk setup with LED backlight behind both monitors and under the desk" width="700">

*The full setup running on the v2 driver: bias lighting behind both monitors plus an under-desk glow.*

---

## Why this exists

I built this out of boredom while waiting for new parts to arrive.

It's a **prototype**. There are probably improvements to be made, but it works, so I don't care.

---

## The idea

Instead of buying a pre-made LED strip, I built a custom "fairy-light style" wiring harness using **5mm yellow LEDs** mounted behind my ultrawide and secondary monitor, plus an under-desk glow.

To control the brightness without a microcontroller and without PWM flicker, I made a simple linear dimmer. The MOSFETs sit on the **ground side** of the LEDs, so the circuit is controlled through ground (low-side switching) instead of through the positive rail.

### What it does

- **Zero PWM flicker:** pure analog brightness control.
- **Full power cutoff:** a DPST switch disconnects both `+12V` and `GND` at once.
- **Expandable:** add more LED branches in parallel.
- **Two independent channels (v2 only):** separate brightness knobs for the main and secondary lighting.

### How the LEDs are mounted

The same LED harness is used on both versions. Only the resistor value changed (33Ω in v1, 68Ω in v2).

<img src="assets/IMG20261220000246.jpg" alt="Back of the monitor showing how the LEDs are attached" width="500">

*Back of the monitor, showing how the LEDs are attached.*

---

## v1.0 (original build)

Powered from USB (5V), boosted to 12V, and controlled with a single **IRFZ44N N-channel MOSFET** and a **10kΩ potentiometer**.

### v1 photos

<img src="assets/IMG20261220000509.jpg" alt="Monitor with LED backlight, v1" width="600">

*The v1 backlight running behind the monitor.*

<img src="assets/IMG20261220000907.jpg" alt="v1 LED controller with potentiometer, switch, step-up converter and MOSFET" width="500">

*The v1 controller: potentiometer, switch, step-up converter and MOSFET.*

### How it works

1. **Power stage:** a 5V USB source feeds the DC-DC step-up converter, boosting it to a steady **12V**.
2. **Isolation switch:** a dual-pole switch cuts off both `+12V` and `GND` when off, so standby power draw is zero.
3. **Low-side MOSFET dimming (control via ground):**
   - `+12V` goes directly to the LED branches.
   - The negative side of all LED branches connects to the **Drain** of the **IRFZ44N**.
   - The **Source** is tied to `GND`.
   - The **10kΩ potentiometer** (wired between `+12V` and `GND`) adjusts the voltage on the MOSFET **Gate**, which changes its resistance and controls how much current can flow back to ground through the LEDs.

> **Note on potentiometer range:** the IRFZ44N only turns on at around 3.8V-4.2V on the gate, so the real brightness adjustment happens in a very, very narrow part of the knob's rotation. In v2, channel 2 improves this with the 5V divider.

### Current handling (v1)

- **In theory:** the MOSFET side should handle around **5A** (with a heatsink) with dimming.
- **In reality:** I don't know the output ratings of the step-up module or the USB breakout board, so the real limit is unknown. It's probably much lower than 5A, especially from a USB port, so test with a small load first.
- **Even more amps:** to push it to these **5A** I would use a **12V DC** PSU instead of the USB port and step-up module (which is what v2 does). If we ran these LEDs at full power constantly we could output around **15-20A**, since MOSFETs don't heat up much when fully open or closed. To push even higher we could use **two MOSFETs** (two heatsinks or one big one) to split the load and get around **10A** with dimming and **30-40A** with the gate fully open (**12V** on the gate).

### Bill of materials (v1)

| Component | Specification / Value | Notes |
| :--- | :--- | :--- |
| **Power input** | USB-C 4-pin breakout board | Small PCB with `VBUS`, `D-`, `D+`, `GND`. Only `VBUS` and `GND` are used. Works with USB-A to USB-C cables (5V input) |
| **Voltage booster** | 5V to 12V DC-DC step-up converter | Set output to `12.0V` before connecting LEDs. Output current rating unknown |
| **Main switch** | DPST switch (2-pole simultaneous) | Disconnects both `+12V` and `GND` at once |
| **MOSFET** | **IRFZ44N** (N-channel, TO-220) | Low-side switch on the LED ground path |
| **Heatsink** | Small aluminum TO-220 heatsink | Optional for small loads, recommended for higher current |
| **Potentiometer** | **10kΩ** linear | Controls gate voltage (`V_GS`) for brightness |
| **LEDs** | **5mm yellow** (~2.1V forward voltage) | Series strings of 5 per branch |
| **Resistors** | **33Ω** (0.25W) | 1 per series string of 5 LEDs (~45mA per branch) |
| **Wiring** | **24 AWG** copper wire | Salvaged from Ethernet (Cat5e/Cat6) cable |

### Wiring (v1)

| From | To | Wire | Description |
| :--- | :--- | :--- | :--- |
| **USB-C breakout** (`VBUS` / `GND`) | Step-up converter (`IN+` / `IN-`) | 24 AWG | 5V DC input (`D-` / `D+` unused) |
| **Step-up converter** (`OUT+` / `OUT-`) | DPST switch (input pins 1 & 2) | 24 AWG | 12V boosted power |
| **DPST switch output `+12V`** | LED branches (resistor side) & potentiometer (right pin) | 24 AWG | Switched `+12V` rail |
| **DPST switch output `GND`** | IRFZ44N `Source` (pin 3) & potentiometer (left pin) | 24 AWG | Switched common ground |
| **Potentiometer middle pin (wiper)** | IRFZ44N `Gate` (pin 1) | 24 AWG | Variable control voltage |
| **LED branches** (cathode side) | IRFZ44N `Drain` (pin 2) | 24 AWG | Low-side return path |

### LED harness (v1)

Each LED branch is **5 yellow 5mm LEDs in series** with one **33Ω (0.25W)** current-limiting resistor:

```text
+12V --[ 33R ]--|>|--|>|--|>|--|>|--|>|-- IRFZ44N Drain (Pin 2)
                 D1   D2   D3   D4   D5    (5x 5mm yellow LEDs)
```

- **Series voltage drop:** 5 x 2.1V = about 10.5V across the LEDs, leaving about 1.5V across the 33Ω resistor.
- **Branch current:** about 45mA at full brightness. This was a bit too high for these LEDs, which is why v2 moved to 68Ω.

---

## v2.0 (current)

A dedicated **12V 3.5A power supply** and **two independent dimming channels**: a high-power one (**IRFZ44N**) and a low-power one (**2N7000**).

### v2 photos

| Power supply | v2 driver |
| :---: | :---: |
| <img src="assets/IMG20261220210824.jpg" alt="12V 3.5A brick power supply under the desk" width="300"> | <img src="assets/IMG20261220210816.jpg" alt="v2 LED driver with potentiometer, MOSFET and heatsink" width="300"> |

### What changed from v1

**Power supply**

- Removed the 4-pin USB-C breakout board (5V) and the 5V to 12V step-up converter (1500mA limit, which really depended on the breakout and converter ratings).
- Switched to a dedicated **12V 3.5A (42W)** power supply.
- Kept the DPST switch that disconnects both `+12V` and `GND` at the same time.

**Two-channel dimmer**

| Channel | MOSFET | Potentiometer | Safe max load | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **1 (main / high power)** | IRFZ44N (TO-220) | 10kΩ, wired straight across 12V (same as v1) | **3A** | Small heatsink recommended |
| **2 (secondary / low power)** | 2N7000 logic-level (TO-92) | New 10kΩ with 5V divider | **150mA** | Runs 6 LED branches (30 LEDs, ~126mA) so it doesn't overheat at 50% dimming |

Together that is about 3.15A of the 3.5A supply, which leaves some headroom.

**Potentiometer wiring**

- **Channel 1** keeps the v1 wiring: the pot sits between `+12V` and `GND` and the wiper goes to the Gate. Dimming still happens in a narrow part of the knob.
- **Channel 2** has a new pot with a divider that limits the gate voltage:
  - A **10kΩ** resistor between `Vin` and `GND` (in parallel with the pot, which drops the bottom resistance to 5kΩ).
  - A **6.8kΩ** resistor (4.7kΩ to 6.8kΩ works) between `+12V` and `Vin`.
  - The middle pin (wiper) goes straight to the 2N7000 **Gate**.

```text
+12V --[ 6.8k ]--+-- Pot pin 1 (Vin)
                 |
                 +--[ 10k ]-- GND   (in parallel with the pot)

Pot pin 3 -------------------- GND
Pot wiper (middle) ----------- 2N7000 Gate
```

This scales the channel 2 gate voltage to about **0V to 5.08V**, so the dimming is spread over the whole knob turn instead of the short ~0-4V cutoff in v1.

**LEDs and wiring**

- Swapped the old 33Ω resistors for a minimum of **68Ω (0.25W)** on every 5-LED series branch (5mm yellow LEDs).
- This drops the branch current from ~45-55mA to a safe **~20-22mA** and fixes the high-power flickering and overheating issue.
- The main **3A power wires** (the `+12V` and the return from the IRFZ44N to the LED strip) are **16 AWG**. Everything else is a mix of regular **24 AWG** wire and wire stripped from an Ethernet cable.

### LED harness (v2)

Each LED branch is **5 yellow 5mm LEDs in series** with one **68Ω (0.25W)** current-limiting resistor:

```text
+12V --[ 68R ]--|>|--|>|--|>|--|>|--|>|-- MOSFET Drain
                 D1   D2   D3   D4   D5    (5x 5mm yellow LEDs)
```

- **Series voltage drop:** 5 x 2.1V = about 10.5V across the LEDs, leaving about 1.5V across the 68Ω resistor.
- **Branch current:** about 22mA at full brightness (adjustable down to zero with the potentiometer).
- **Parallel expansion:** multiple 5-LED branches are wired in parallel between `+12V` and the MOSFET Drain to cover the ultrawide monitor, the secondary monitor and the under-desk area. In theory the main channel could carry about 130 branches at 3A.

### Bill of materials (v2)

| Component | Specification / Value | Notes |
| :--- | :--- | :--- |
| **Power supply** | 12V 3.5A (42W) DC brick | Replaces the USB-C breakout and step-up converter |
| **Main switch** | DPST switch (2-pole simultaneous) | Disconnects both `+12V` and `GND` at once |
| **MOSFET (main)** | **IRFZ44N** (N-channel, TO-220) | Channel 1, low-side switch, up to 3A |
| **MOSFET (secondary)** | **2N7000** (N-channel, TO-92) | Channel 2, low-side switch, up to 150mA |
| **Heatsink** | Small aluminum TO-220 heatsink | For the IRFZ44N |
| **Potentiometers** | 2x **10kΩ** linear | One per channel, controls gate voltage |
| **Divider resistors** | 1x **6.8kΩ** + 1x **10kΩ** | Channel 2 potentiometer only |
| **LEDs** | **5mm yellow** (~2.1V forward voltage) | Series strings of 5 per branch |
| **LED resistors** | **68Ω** (0.25W) minimum | 1 per series string of 5 LEDs |
| **Main power wiring** | **16 AWG** copper wire | The 3A path: `+12V` and the IRFZ44N return to the LED strip |
| **Other wiring** | **24 AWG** copper wire | Mix of regular 24 AWG and wire stripped from Ethernet (Cat5e/Cat6) cable |

### Wiring (v2)

| From | To | Description |
| :--- | :--- | :--- |
| **12V PSU** (`+` / `-`) | DPST switch (input pins) | Main power |
| **DPST output `+12V`** | LED branches (resistor side), channel 1 pot (right pin) & channel 2 6.8kΩ divider resistor | Switched `+12V` rail |
| **DPST output `GND`** | Both MOSFET `Source` pins, channel 1 pot (left pin), channel 2 pot ground end & channel 2 10kΩ divider resistor | Switched common ground |
| **Pot wiper (each)** | That channel's MOSFET `Gate` | Ch1: ~0-12V, Ch2: ~0-5V |
| **LED branches (cathode side)** | Matching MOSFET `Drain` | Low-side return path |

**Wire gauge:** the 3A main path (`+12V` to the LED strip and the IRFZ44N `Drain` return) uses **16 AWG**. Pot, gate and low-current connections use 24 AWG.

### Pinouts (quick reminder)

- **IRFZ44N** (text facing you, pins down): Left = `Gate` | Middle = `Drain` (LED -) | Right = `Source` (GND)
- **2N7000** (flat side facing you, pins down): Left = `Source` (GND) | Middle = `Gate` | Right = `Drain` (LED -)

**Safety note:** the metal tab on the back of the IRFZ44N and any attached heatsink are connected to the **Drain**. Make sure the heatsink is insulated and does not touch `+12V`, `GND`, or metal PC/monitor parts.

---

## v1 vs v2 comparison

### Side by side

| v1.0 driver | v2.0 driver |
| :---: | :---: |
| <img src="assets/IMG20261220000907.jpg" alt="v1 LED controller" width="300"> | <img src="assets/IMG20261220210816.jpg" alt="v2 LED driver" width="300"> |
| USB powered, one channel | 12V 3.5A supply, two channels |

### Specs

| | **v1.0** | **v2.0 (current)** |
| :--- | :--- | :--- |
| **Power** | USB-C 5V breakout + 5V to 12V step-up converter | Dedicated **12V 3.5A (42W)** power supply |
| **Output limit** | ~1.5A, depends on the breakout and step-up ratings | 3.5A total (3A + 150mA used) |
| **Channels** | 1 | **2** |
| **MOSFETs** | IRFZ44N | IRFZ44N (main) + 2N7000 (secondary) |
| **Gate control** | Pot straight across 12V, dimming only in a very narrow part of the knob | Channel 1 unchanged (same as v1). Channel 2 uses a resistor divider to limit the gate to **~0 to 5V** |
| **LED resistor** | 66Ω per 5-LED branch | **78Ω** per 5-LED branch |
| **Branch current** | ~20-30mA | **~20-22mA** |
| **Wiring** | 24 AWG (Ethernet cable wire) | **16 AWG** for the 3A main power path, 24 AWG for the rest |
| **Known issues** | Power limited by the USB parts, LEDs overdriven, high-power flicker and heat | Channel 1 still has the narrow dimming range |

---

## Future improvements

It's a prototype, so there's room to improve, **but it works.**

- 3D-print a compact under-desk enclosure for the potentiometer knobs and DPST toggle switch.
- Make a new pwm one **12V 15A** for my main workbench (**WIP**)

---

<sub>Ain't nothing like dirty desks, hot glue burns and hours of staring at a knob that only works in the middle 2% of its rotation. Also making the LED strips is so so boring.</sub>
