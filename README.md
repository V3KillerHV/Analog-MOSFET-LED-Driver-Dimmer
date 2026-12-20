# <span style="color:#1E90FF">Analog MOSFET LED Dimmer</span> & Custom Desk Backlight (12V)

![Analog](https://img.shields.io/badge/Analog-1E90FF?style=for-the-badge)
![12V](https://img.shields.io/badge/12V-1E90FF?style=for-the-badge)
![IRFZ44N](https://img.shields.io/badge/IRFZ44N-1E90FF?style=for-the-badge)
![No Microcontroller](https://img.shields.io/badge/No_Microcontroller-1E90FF?style=for-the-badge)
![Prototype](https://img.shields.io/badge/Prototype-1E90FF?style=for-the-badge)
![DIY](https://img.shields.io/badge/DIY-1E90FF?style=for-the-badge)

A simple DIY analog brightness controller and custom LED ambient lighting setup for behind-the-monitor bias lighting and an under-desk glow. Powered from USB (5V), boosted to 12V, and controlled with an **IRFZ44N N-channel MOSFET** and a **10kΩ potentiometer**.

<img src="assets/IMG20261220000509.jpg" alt="Monitor with LED backlight" width="600">

---

## Why this exists

I built this out of boredom while waiting for new parts to arrive.

It's a **prototype**. There are probably improvements to be made, but it works, so I don't care.

---

## The idea

Instead of buying a pre-made LED strip, I built a custom "fairy-light style" wiring harness using **5mm yellow LEDs** mounted behind my ultrawide and secondary monitor, plus an under-desk glow.

To control the brightness without a microcontroller and without PWM flicker, I made a simple linear dimmer. The MOSFET sits on the **ground side** of the LEDs, so the circuit is controlled through ground (low-side switching) instead of through the positive rail.

### What it does

- **Zero PWM flicker:** pure analog brightness control.
- **USB-C powered:** a tiny 4-pin USB-C breakout board feeds a 5V to 12V DC-DC step-up converter.
- **Full power cutoff:** a DPST switch disconnects both `+` and `-` lines at once.
- **Expandable:** add more LED branches in parallel.

### Current handling

- **In theory:** the MOSFET side should handle around **5A** (with a heatsink) with dimming.
- **In reality:** I don't know the output ratings of the step-up module or the USB breakout board, so the real limit is unknown. It's probably much lower than 5A, especially from a USB port, so test with a small load first. 
- **Even more amps:** To push it to these **5A** i would use **12v dc** psu instead of USB port and step up module. If we were to run these leds at full power constantly we could output around **15-20A** since mofsets don't heat up much when fully open or closed. To push even higher we could you **two mofsets**(two heatsinks or one big) to split the load and get around **10A** with dimmimg and **30-40A** on fully open gate(**12V** on gate)
---

## The build

### The controller

<img src="assets/IMG20261220000907.jpg" alt="LED controller with potentiometer, switch, step-up converter and MOSFET" width="500">

### How the LEDs are mounted

<img src="assets/IMG20261220000246.jpg" alt="Back of the monitor showing how the LEDs are attached" width="500">

---

## Bill of materials

| Component | Specification / Value | Notes |
| :--- | :--- | :--- |
| **Power input** | USB-C 4-pin breakout board | Small PCB with `VBUS`, `D-`, `D+`, `GND`. Only `VBUS` and `GND` are used. Works with USB-A to USB-C cables (5V input) |
| **Voltage booster** | 5V to 12V DC-DC step-up converter | Set output to `12.0V` before connecting LEDs. Output current rating unknown |
| **Main switch** | DPST switch (2-pole simultaneous) | Disconnects both `+12V` and `GND` at once |
| **MOSFET** | **IRFZ44N** (N-channel, TO-220) | Low-side switch on the LED ground path |
| **Heatsink** | Small aluminum TO-220 heatsink | Optional for small loads, recommended for higher current |
| **Potentiometer** | **10kΩ** linear | Controls gate voltage (`V_GS`) for brightness |
| **LEDs** | **5mm yellow** (~2.1V forward voltage) | Series strings of 5 per branch |
| **Resistors** | **66Ω** (0.25W) | 1 per series string of 5 LEDs |
| **Wiring** | **24 AWG** copper wire | Salvaged from Ethernet (Cat5e/Cat6) cable |

---

## How it works

1. **Power stage:** a 5V USB source feeds the DC-DC step-up converter, boosting it to a steady **12V**.
2. **Isolation switch:** a dual-pole switch cuts off both `+12V` and `GND` when off, so standby power draw is zero.
3. **Low-side MOSFET dimming (control via ground):**
   - `+12V` goes directly to the LED branches.
   - The negative side of all LED branches connects to the **Drain** of the **IRFZ44N** N-channel MOSFET.
   - The **Source** is tied to `GND`.
   - The **10kΩ potentiometer** (wired between `+12V` and `GND`) adjusts the voltage on the MOSFET **Gate**, which changes its resistance and controls how much current can flow back to ground through the LEDs.

> **Note on potentiometer range:** the IRFZ44N only turns on at around 3.8V-4.2V on the gate, so the real brightness adjustment happens in a very very narrow part of the knob's rotation.

---

## Wiring and pinout guide

### 1. System wiring

| From | To | Wire | Description |
| :--- | :--- | :--- | :--- |
| **USB-C breakout** (`VBUS` / `GND`) | Step-up converter (`IN+` / `IN-`) | 24 AWG | 5V DC input (`D-` / `D+` unused) |
| **Step-up converter** (`OUT+` / `OUT-`) | DPST switch (input pins 1 & 2) | 24 AWG | 12V boosted power |
| **DPST switch output `+12V`** | LED branc7hes (resistor side) & potentiometer (right pin) | 24 AWG | Switched `+12V` rail |
| **DPST switch output `GND`** | IRFZ44N `Source` (pin 3) & potentiometer (left pin) | 24 AWG | Switched common ground |
| **Potentiometer middle pin (wiper)** | IRFZ44N `Gate` (pin 1) | 24 AWG | Variable control voltage |
| **LED branches** (cathode side) | IRFZ44N `Drain` (pin 2) | 24 AWG | Low-side return path |

### 2. IRFZ44N pinout (front text facing you, pins pointing down)

- **Pin 1 (left):** `Gate`, connected to the potentiometer middle pin
- **Pin 2 (center):** `Drain`, connected to the LED negative (`-`)
- **Pin 3 (right):** `Source`, connected to `GND`

**Safety note:** the metal tab on the back of the IRFZ44N and any attached heatsink are connected to **Pin 2 (Drain)**. Make sure the heatsink is insulated and does not touch `+12V`, `GND`, or metal PC/monitor parts.

---

## LED harness construction

Each LED branch is **5 yellow 5mm LEDs in series** with one **33Ω (0.25W)** current-limiting resistor:

```text
+12V --[ 33R ]--|>|--|>|--|>|--|>|--|>|-- IRFZ44N Drain (Pin 2)
                 D1   D2   D3   D4   D5    (5x 5mm yellow LEDs)
```

- **Series voltage drop:** 5 x 2.1V = about 10.5V across the LEDs, leaving about 1.5V across the 33Ω resistor.
- **Branch current:** about 45mA at full brightness (adjustable down to zero with the potentiometer).
- **Parallel expansion:** multiple 5-LED branches are wired in parallel between `+12V` and the MOSFET Drain to cover the ultrawide monitor, the secondary monitor and the under-desk area.

---

## Future improvements

It's a prototype, so there's room to improve, but it works.

- 3D-print a compact under-desk enclosure for the potentiometer knob and DPST toggle switch.

---

<sub>Ain't nothing like dirty desks, hot glue burns and hours of staring at a knob that only works in the middle 2% of its rotation. Also making the led strips is so so boring.</sub>
