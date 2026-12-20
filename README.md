# Rembrandt

**R**obust **EMB**edding **R**adio **A**utoencoder for **N**oisy **D**istant **T**ransmission.

![Rembrandt](docs/rembrandt.png)

## Rembrandt 1

Neural slow-scan television for amateur radio. A picture goes into the transmitter and comes out the other end
as a picture, in about 30 seconds. There is no scan line, no bitstream and no image codec: a neural encoder turns
the picture straight into the radio signal, and a neural decoder turns what arrives back into the picture. Both
are trained together through a simulated radio channel, so the system learns by itself what to protect, and a
weak or fading signal gives a softer picture instead of noise bars and torn lines. Planned as a plain C library
with no dependencies.

Two modes are planned:

| | Rembrandt SSB | Rembrandt FM |
|---|---|---|
| For | HF | VHF, UHF and satellites |
| Signal | 2.4 kHz wide OFDM through an SSB transmitter | Constant envelope, sent by an FM transmitter |
| Received with | An SSB receiver | An SDR (from I/Q, for the best range), or the loudspeaker audio of an ordinary FM radio |
| Sister project | Mondrian (HF voice) | Escher (VHF/UHF voice) |

**Status: placeholder.** Work started on 20 December 2026, on the SSB mode. Nothing to run yet, and nothing has
been on the air.
