# Clap-Controlled Mixed-Signal Alarm Timer

<p align="center">
  <img src="assets/hero/complete-breadboard.jpg" alt="Completed clap-controlled mixed-signal alarm timer on breadboards" width="760">
</p>

<p align="center">
  A hardware-only alarm timer built with analog signal conditioning and discrete digital logic.
</p>

The circuit combines an electret microphone, LM358 amplifier, diode-RC envelope detector, Schmitt-trigger pulse shaping, an NE555 timebase, cascaded counters, priority-encoded time selection, alarm latch, and five seven-segment displays. It has seven selectable times from 30 seconds to 60 minutes, pause/resume, clap-based shutoff, and a lockout state after completion.

No microcontroller, FPGA, or software is used in the signal or control path.

## Results

| Test | Result |
|---|---:|
| Selectable alarm times | 7 modes: 30 s, 1, 5, 10, 20, 30 and 60 min |
| Clap detection | 96% single-pulse detection across 200 trials |
| Duplicate triggers | Reduced by 90% after final pulse conditioning |
| Timing accuracy | Within 0.5% across all 7 modes |
| Accelerated terminal-count tests | 140/140 passed |
| Displays | Four timer digits and one clap-count digit |

## How it works

```mermaid
flowchart TD
    MIC["Electret microphone"] --> AMP["LM358 amplifier"]
    AMP --> ENV["Diode-RC envelope detector"]
    ENV --> SCH["74HC14 + diode clamp"]
    SCH --> CGATE["Clap gate"]
    CGATE --> CC["Clap counter + display"]

    CLK["NE555 timebase"] --> PGATE["Run / pause gate"]
    PGATE --> TC["Decimal + mod-6 counters"]
    TC --> DISP["Four-digit timer display"]
    TC --> MUX["Time-selection MUX"]

    SW["Time switches"] --> ENC["Priority encoder"]
    ENC --> MUX
    MUX --> LATCH["NAND alarm latch"]
    LATCH --> ALARM["Buzzer + alarm LED"]
    LATCH --> CGATE

    CC --> DONE["Nine-clap decode"]
    DONE --> LATCH
    DONE --> LOCK["Stop timer + disable MUX + completion LED"]
```

The timer and clap detector operate separately until the selected time is reached. The timer then sets the alarm latch and enables the clap counter. The ninth clap clears the alarm and stops the circuit until reset.

For a signal-by-signal explanation, see [Architecture](docs/ARCHITECTURE.md).

## Clap detection

A clap is a short, oscillating analog waveform, so connecting the microphone directly to a counter caused multiple counts. The final signal path is:

```text
microphone -> LM358 amplifier -> diode-RC envelope detector
           -> 74HC14 Schmitt trigger -> diode clamp -> clap counter
```

The envelope detector turns the sound burst into a slower voltage pulse. The Schmitt trigger gives it clean digital edges, and the final diode clamp removes the extra transition that was still causing duplicate counts.

<p align="center">
  <img src="assets/schematics/clap-signal-chain.png" alt="Falstad schematic of the clap signal-conditioning chain" width="820">
</p>



| Microphone input | Amplified waveform | Conditioned clap pulse |
|---|---|---|
| ![Microphone input](assets/scope/microphone-input.jpg) | ![Amplified waveform](assets/scope/amplified-waveform.jpg) | ![Conditioned clap pulse](assets/scope/conditioned-clap-pulse.jpg) |

Clap pulses are blocked until the alarm is active, so background sound cannot advance the counter early.

## Timer and alarm-time selection

An NE555 in astable mode generates the approximately 1 Hz clock. A gated clock input provides pause/resume without clearing the current count. Cascaded 74LS390 stages track seconds and minutes, with custom mod-6 reset logic for the tens positions.

Counter outputs are combined to detect the seven alarm times. An eight-switch bank selects OFF or one of the seven modes, and a priority encoder drives the multiplexer select lines.

```text
OFF | 30 s | 1 min | 5 min | 10 min | 20 min | 30 min | 60 min
```

<p align="center">
  <img src="assets/schematics/timer-counter-chain.png" alt="Falstad view of the timer and counter chain" width="820">
</p>

| Accelerated NE555 output | Clock blocked during pause |
|---|---|
| ![Accelerated NE555 output](assets/scope/accelerated-ne555-clock.jpg) | ![Clock blocked during pause](assets/scope/gated-clock-pause.jpg) |

## Alarm latch and lockout

The selected timer condition is brief, but the alarm needs to stay on. A cross-coupled NAND latch holds the alarm state until the clap counter reaches nine or the reset button is pressed.

At nine claps, the control logic:

- turns off the alarm;
- stops the timer;
- disables the time-selection multiplexer;
- turns on the completion LED; and
- holds that state until reset.

The NAND latch replaced an earlier latch-IC implementation that did not behave reliably after the full circuit was connected. The final reset and set logic was built from the gates already available on the breadboard.

<p align="center">
  <img src="assets/schematics/alarm-control-logic.png" alt="Falstad view of the alarm and lockout logic" width="820">
</p>

## Display and controls

Four 7447 BCD-to-seven-segment decoders drive the timer display. A fifth display shows the clap count. The controls provide time selection, run/pause, and reset, while LEDs show clock, alarm, and completion state.

## Testing

Testing results and oscilloscope captures are included in [Verification](docs/VERIFICATION.md).

## Complete circuit

<p align="center">
  <img src="assets/schematics/complete-falstad-circuit.png" alt="Complete Falstad model of the alarm timer" width="900">
</p>

Falstad was used to plan the signal routing, counter rollover, preset decoding, and control logic before and during the breadboard build.

## Repository contents

```text
.
├── README.md
├── assets/
│   ├── hero/
│   ├── schematics/
│   └── scope/
└── docs/
    ├── ARCHITECTURE.md
    ├── COMPONENTS.md
    ├── DESIGN_DECISIONS.md
    └── VERIFICATION.md
```

## Limitations and possible improvements

The breadboard build is sensitive to loose connections, component tolerances, long signal paths, and background noise. A PCB would make the circuit cleaner and more repeatable. A crystal-derived clock would improve timing accuracy, and an adjustable detection threshold would make the microphone input easier to tune for different rooms.
