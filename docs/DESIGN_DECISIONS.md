# Design Decisions

## Building it without a microcontroller

The timer, clap detector, alarm state, displays, and reset behavior are all implemented directly in hardware. This made signal quality, logic polarity, counter rollover, and reset timing part of the circuit design instead of software behavior.

## Cleaning up the clap signal

Connecting the amplified microphone output directly to the counter produced multiple counts from one clap. The envelope detector slowed the sound burst into one voltage pulse, the Schmitt trigger cleaned up the edges, and the final diode clamp removed the extra transition that remained.

## Decimal counter chain

74LS390 counters map naturally to decimal seconds and minutes. Extra gates reset the tens-of-seconds and tens-of-minutes stages at six instead of ten. At the normal 1 Hz rate, the ripple-counter approach kept the circuit simpler while still meeting the timing needs of the alarm.

## One switch for each alarm time

The first selector used a binary switch pattern. The final version uses one switch per option, followed by a priority encoder and multiplexer. This is easier to use and still produces the three-bit selection needed by the circuit.

## Pausing without losing the count

The pause control blocks the clock on its way to the counters. The NE555 keeps running, but the displayed count stays fixed and continues from the same value when pause is released.

## Keeping the alarm on

The selected timer condition only lasts for one counter state. A cross-coupled NAND latch stores that event and keeps the buzzer active until the clap shutoff or reset signal arrives.

## Stopping at nine claps

An earlier version could roll over and require another group of claps. The final logic detects nine claps and locks the system before the counter can roll over. This turns off the alarm, stops the timer, disables the selector, and lights the completion LED.

