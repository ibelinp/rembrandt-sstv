# Rembrandt

**R**obust **EMB**edding **R**adio **A**utoencoder for **N**oisy **D**istant **T**ransmission.

![Rembrandt](docs/rembrandt.png)

## Rembrandt 1

Neural slow-scan television for HF radio. A picture goes into an SSB transmitter as a 2.4 kHz wide OFDM
signal and comes out the other end as a picture, in about 30 seconds. There is no scan line, no bitstream and
no image codec: a neural encoder turns the picture straight into the complex values of the carriers, and a
neural decoder turns what arrives back into the picture. Both are trained together through a simulated HF
channel, so the system learns by itself what to protect, and a weak or fading signal gives a softer picture
instead of noise bars and torn lines. Sister project of Mondrian
(HF voice) and Escher (VHF/UHF voice). Planned as a plain C library with no dependencies.

**Status: placeholder.** Work started on 20 December 2026. Nothing to run yet, and nothing has been on the air.
