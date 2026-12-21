# Architecture

The circuit has four main sections:

1. clap detection and pulse shaping;
2. the NE555 clock and counter chain;
3. alarm-time selection; and
4. the alarm latch, clap shutoff, and reset logic.

## Operating sequence

1. The user selects OFF or one of seven alarm times.
2. The priority encoder sends a three-bit selection to the multiplexer.
3. RUN allows the NE555 clock to reach the timer counters.
4. The counters advance and update the four-digit display.
5. Reaching the selected time sets the alarm latch.
6. The buzzer turns on and the clap counter is enabled.
7. Each accepted clap advances the clap display.
8. The ninth clap turns off the alarm and stops the timer.
9. The circuit stays locked until reset.

## Clap-detection path

```text
electret microphone
    -> LM358 amplifier
    -> diode-RC envelope detector
    -> 74HC14 Schmitt trigger
    -> diode clamp
    -> alarm-enabled gate
    -> clap counter
    -> BCD decoder and seven-segment display
```

- **LM358:** amplifies the microphone output.
- **Envelope detector:** turns the fast sound waveform into a slower voltage pulse.
- **Schmitt trigger:** gives the pulse clean digital edges and rejects small fluctuations around the threshold.
- **Diode clamp:** removes the remaining transition that caused duplicate counts.
- **Alarm gate:** blocks clap pulses until the alarm is active.

## Timer path

```text
NE555 oscillator
    -> run/pause gate
    -> seconds decade counter
    -> tens-of-seconds mod-6 counter
    -> minutes decade counter
    -> tens-of-minutes mod-6 counter
```

The NE555 is tuned to approximately 1 Hz. The pause control blocks the clock before it reaches the counters, so the displayed time is held rather than cleared. The 74LS390 stages provide decimal counting, with extra gates resetting the tens positions after six counts.

## Alarm-time selection

| Selection | Time |
|---:|---|
| 0 | OFF |
| 1 | 30 seconds |
| 2 | 1 minute |
| 3 | 5 minutes |
| 4 | 10 minutes |
| 5 | 20 minutes |
| 6 | 30 minutes |
| 7 | 60 minutes |

The switch bank feeds a priority encoder, which drives the three multiplexer select lines. Counter outputs are combined to detect each alarm time, and the multiplexer passes the selected condition to the alarm latch. If more than one switch is enabled, the priority encoder decides which setting is used.

## Alarm latch

The timer only reaches the selected count briefly, but the alarm must remain on. A cross-coupled NAND latch holds the alarm state after the timer condition passes.

While the latch is set, it:

- keeps the buzzer and alarm LED active;
- enables the clap counter; and
- waits for the nine-clap shutoff signal or manual reset.

The buzzer is driven with the clock signal, so it sounds in pulses instead of producing one continuous tone.

## Nine-clap shutoff and lockout

An earlier version could roll over and require another set of claps. The final circuit stops at nine before that rollover occurs.

At nine claps:

- the alarm latch is cleared;
- the timer clock is blocked;
- the multiplexer is disabled;
- the completion LED turns on; and
- additional claps are ignored.

Reset clears the timer, clap count, alarm latch, and completion state for the next run.

## Displays

Four 7447 BCD-to-seven-segment decoders drive the timer digits. A fifth decoder and display show the clap count. The displays also made it easier to check the counter states while debugging.
