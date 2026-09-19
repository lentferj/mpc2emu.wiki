# §AKAIVFR — S3000XL velocity→filter is keygroup byte 151 (2026-08-16, measured)


The field is not where inherited S1000 documentation puts it. Offsets 9/10/11
(`V_FREQ`/`P_FREQ`/`E_FREQ`) are the **S1000** positions and are genuinely dead —
writing 0, 40 and 88 to offset 9 produced no change at two velocities. The live
fields are in the **S3000 extension** past the S1000's 150-byte keygroup:

```
151  Velocity  -> Filter Frequency
152  LFO2      -> Filter Frequency
153  Envelope2 -> Filter Frequency
```

Located because Jan set those three on the panel and the values appeared at
exactly those offsets. Per keygroup and independent (wrote KG1=40, KG2 unchanged);
clamps to ±50 (wrote 90, read back 50).

```
FILFRQ 48   byte151  0  ->  v30 −68.7 dBFS   v120 −45.2
            byte151 12  ->  v30 −72.8        v120 −23.1   loud end +22 dB
            byte151 25  ->  v30 −74.1        v120  −1.0
```

**It saturates.** Past ~12–25 the sweep stops growing because the quiet end has
bottomed out, so most of the ±50 the field accepts is unusable, and the
saturation point moves with the base — ~25 at `FILFRQ 72`, ~12 at 48.

An earlier reading at `FILFRQ 72` concluded that positive depth only darkens
quiet notes and never opens loud ones. That was an artefact of a base already
open enough to hit the ceiling. **Calibrate at the base the material uses.**

Applied end to end: 21 programs reconverted, 24 bytes pushed to RAM over SysEx
with no media, **+25.3 dB at v120, reproducible to 0.1 dB** over four interleaved
A/B pairs.

### Measurement traps paid for tonight

* Spectral centroid is meaningless at the noise floor — a closed filter reported
  "12429 Hz", which is the centroid of noise. Always read the peak beside it.
* A depth must be measured at **two velocities**. At one, a live field and a dead
  one look identical.
* A sweep measured as the last of an ascending series read 22 dB below the same
  configuration measured in isolation. The interleaved repeat settled it: the
  configuration is stable to 0.1 dB and the sweep's analysis window was at fault.
  Three explanations were proposed and wrong before the repeat was run.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
