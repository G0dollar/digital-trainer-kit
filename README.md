# Digital IC Trainer Kit Simulator

A browser-based simulator of a classic digital IC trainer kit, the green-PCB lab box used in digital electronics courses. Plug wires between jacks, drop 74LS-series ICs into ZIF sockets, flip toggle switches and watch LEDs, 7-segment displays, a logic probe and a logic analyser respond.

It is a **single self-contained HTML file**: no build step, no dependencies, no network access needed. It works on desktop and on phones.

## Quick start

## What is on the board

| Section | Details |
|---|---|
| **Power** | Rocker switch with a lamp. Everything is dead until it is on. |
| **Output section** | 20 LEDs (L20 to L1), each with its own input jack. |
| **7-segment displays** | Two displays, inputs A3–A0 and B3–B0 (BCD / hex, shows 0–F). |
| **IC sockets** | Five 20-pin ZIF sockets (U1–U5). Every pin has a jack. VCC and GND jacks above and below each socket. |
| **Clock section** | Variable-frequency clock (0.2–20 Hz), a **Slow ×0.1** mode, and **Single-step** with a manual **Step** button. |
| **Pulser** | Push-button that outputs a clean pulse while held. |
| **Logic probe** | H and L lamps, plus a PULSE lamp that flashes on any change and counts rising edges. |
| **Input section** | 20 toggle switches (S20 to S1), each with its own output jack (IP20 to IP1). |
| **Logic analyser** | Four channels (CH1–CH4) drawn on a live graph. |

## Available ICs

| IC | Function | Pins |
|---|---|---|
| 74LS00 | Quad 2-input NAND | 14 |
| 74LS02 | Quad 2-input NOR | 14 |
| 74LS04 | Hex NOT | 14 |
| 74LS08 | Quad 2-input AND | 14 |
| 74LS10 | Triple 3-input NAND | 14 |
| 74LS11 | Triple 3-input AND | 14 |
| 74LS20 | Dual 4-input NAND | 14 |
| 74LS27 | Triple 3-input NOR | 14 |
| 74LS32 | Quad 2-input OR | 14 |
| 74LS86 | Quad 2-input XOR | 14 |
| 74LS138 | 3-to-8 decoder / demultiplexer | 16 |
| 74LS139 | Dual 2-to-4 decoder / demultiplexer | 16 |
| 74LS148 | 8-to-3 priority encoder | 16 |
| 74LS151 | 8-to-1 multiplexer | 16 |
| 74LS153 | Dual 4-to-1 multiplexer | 16 |
| 74LS76 | Dual master-slave JK flip-flop with PRE and CLR | 16 |
| 74LS90 | Decade (divide-by-2 and divide-by-5) counter | 14 |

Pin numbers on the board follow the real chip. For a 14-pin IC the left side runs 1 to 7 downwards, pin 8 sits beside pin 7, and the right side rises to pin 14. Pins the chip does not have are blank and do not accept wires.

## How to use it

- **Wiring:** tap one jack, then another. Any number of wires can share a jack.
- **Select a wire:** tap it. Then use **Delete**, **Recolour** or **Move end A/B**.
- **Trace net:** turn it on and tap any jack to highlight everything electrically connected to it, with its level (HIGH, LOW or floating).
- **Undo / Redo:** covers wires and IC changes. Toggles and power are not in the history. Undo also cancels a half-started wire. Keyboard: `Ctrl+Z`, `Ctrl+Y`, `Delete`.
- **View:** Zoom +/−, Fit, pinch, mouse wheel, **Rotate** to turn the board 90°. The view is fixed — the kit cannot be dragged or scrolled off screen. In a portrait window the board rotates automatically so it fills the screen.
- **Save / Load:** the circuit autosaves in the browser (`localStorage`). **Save / Load** produces a text code you can copy to move or share a circuit.
- **Help:** in-app panel with the same information.

### Warnings

The amber box shows a message when something is wrong:

- **Short circuit** (VCC joined to GND). Power is cut until you remove the wire.
- **Output clash** (two outputs driving one net high and low). Shown as LOW.
- **IC has no power** (VCC or GND pin not wired).
- **Unstable circuit** (outputs still changing after 40 passes: an oscillator or a race).
- **PRE and CLR released together** on a 7476, which is indeterminate on real hardware.

### Floating inputs

Unwired **IC inputs float HIGH**, as TTL inputs really do. Unwired **LEDs and display inputs read LOW** (off), because they only show a level that something drives. A 74LS90 with its reset pins unwired is therefore held at 9 until R0 and R9 are tied to GND.

## How the simulation works

- **Nets:** wires are merged into nets with a union-find. All jacks in a net share one value.
- **Sources:** VCC jacks (1), GND jacks (0), toggles, the clock and the pulser drive nets. Each IC drives its output pins.
- **Settling:** ICs are evaluated one after another, each seeing the latest values, repeated until nothing changes or 40 passes. Updating in sequence lets cross-coupled latches settle instead of oscillating.
- **Conflicts:** if two drivers disagree, the net resolves LOW and a clash warning is raised.
- **Power:** an IC only works when its VCC pin sees HIGH and its GND pin sees LOW.
- **Clocked parts:** the 74LS76 and 74LS90 trigger on the **falling** clock edge. After each edge the circuit settles again, so ripple counters (QA wired to CKB) work.
- **74LS76:** active-low PRE and CLR. With both low, Q and Q̄ are both 1. After release, Q goes to 1 if PRE is still low, 0 if CLR is still low, and 1 (with a warning) if both are released together.
- **74LS90:** R9 reset (sets 9) takes priority over R0 reset (sets 0). QA to CKB gives BCD counting.
- **Socket mapping:** the IC sits at the top of the 20-pin socket, so IC pin *p* above half the pin count maps to socket pin `20 − (n − p)`.
- **Logic analyser:** one sample per simulation event (a toggle, a clock edge, a wiring change), not per millisecond.

## Limitations

- No propagation delay, setup/hold timing, glitches or fan-out limits. Logic is ideal and zero-delay.
- The 74LS76 is modelled as falling-edge triggered rather than true pulse-triggered master-slave.
- No open-collector, tri-state or analogue behaviour.
- Only the ICs listed above exist.

## Example circuits

- **Basic gates:** toggles to a 7400, output to an LED. Check the NAND truth table.
- **Full adder:** two 74LS86 XOR gates for the sum, 74LS08 and 74LS32 for the carry. Or use a 74LS151 or 74LS153 as a function generator, or a 74LS138 with a 74LS20 (4-input NAND) for sum and carry.
- **Decade counter:** pulser to CKA, QA to CKB, QA–QD to LEDs or a display, R0 and R9 pins to GND.
- **Asynchronous counter:** 74LS76 with J and K left floating (HIGH), Q̄ of each stage feeding the next clock.
- **Priority encoder:** toggles into the 74LS148 inputs (active-low), outputs to LEDs or a display.

## Adding an IC

ICs are defined in the `DEFS` object near the top of the script. Each entry gives the pin count, VCC and GND pins, pin names, a state initialiser, a combinational function and, for clocked parts, an edge function.

```js
'7404': { t: '74LS04 Hex NOT', d: gate(L04, a => !a) }
```

Gate-style ICs can reuse the `gate` (2-input) and `gateM` (3 and 4-input) helpers with a pin layout. Anything else supplies its own `comb(ic, rd)` where `rd(pin)` returns the current 0 or 1 on an IC pin and the function returns `{ pin: value }` for the outputs. Add `edge(ic, rd)` for flip-flops and counters. It returns 1 when it changed state.

## Browser support

Any current Chrome, Edge, Firefox or Safari, on desktop or mobile.
