# Main Components

| Function | Principal implementation |
|---|---|
| Acoustic input | Electret microphone |
| Analog amplification | LM358 operational amplifier |
| Envelope extraction | Diode, resistor and capacitor network |
| Digital pulse restoration | 74HC14 Schmitt-trigger inverter stages |
| Residual-edge suppression | Diode clamp |
| Base clock | NE555 astable oscillator with adjustable resistance |
| Time and clap counting | 74LS390 counter stages in the final implementation |
| Decimal display decoding | 7447 BCD-to-seven-segment decoders |
| User display | Four timer digits plus one clap-count digit |
| Interval selection | Eight-switch bank, priority encoder and multiplexer |
| State retention | Cross-coupled NAND alarm latch |
| Control logic | AND/NAND gates for rollover, clap gating, reset and lockout |
| Outputs | Buzzer, clock/alarm/completion LEDs |
| User controls | Interval switches, run/pause control and manual reset |

