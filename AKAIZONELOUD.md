# §AKAIZONELOUD — the AKAI reader drops per-zone loudness, and writes +1 dB where it means unity (2026-08-23)


Predicted by s3ked while reviewing [§AKAITUNEREAD](AKAITUNEREAD) — "if your reader drops zone
loudness offsets the way it mis-scales zone tune" — and confirmed the same
minute. It is a second defect on the same function, with the same history.

`parsers/akai_s3000_parser.py`, in the `ZoneMapping(...)` construction:

    volume=1.0,

Two faults again:

1. **The source value is discarded.** `parse_program_bytes` reads VLOUD1 into
   the zone dict — the octave-stack program carries `loudness = -20, -8, -20`
   on its three octave layers — and `build_preset_from_program` never looks at
   it. Every AKAI-sourced zone leaves the reader at the same level.
2. **The constant is in the wrong unit.** `ZoneMapping.volume` is documented
   `# dB, -96..+12`, where unity is **0.0**. `1.0` is therefore **+1 dB**, not
   "full scale" — a small spurious lift on every zone we read from an AKAI
   source, on top of the dropped offset.

### The same twelve-day gap, in the same direction

`writers/akai_s3000_writer.py` already carries the correct law, added
2026-08-17, and its comment says exactly what happened on the write side:

    VLOUD1, the per-zone level offset. Dropped entirely until 2026-08-17 --
    the encoder was in place and nothing ever set 'loudness', so 14.8% of
    corpus zones lost their level offset in silence.

    MEASURED (s3ked, 2026-08-17): dB = 0.60576 * VLOUD1 - 20.1778,
    r2 0.999896 over -50..+20

So the write half was measured, fitted and wired; the read half still hands it
a constant. **14.8% of corpus zones** carry a level offset, per that same
measurement.

### This is now a pattern, not two coincidences

Two fields, same function, same shape:

| field | writer fixed | reader still wrong |
|---|---|---|
| zone tune (VTUNO/KGTUNO) | 2026-08-11, factor 2.56 | `// 16`, and no coarse split |
| zone loudness (VLOUD1) | 2026-08-17, 0.60576 dB/unit | `volume=1.0`, source ignored |

Both times the work went into making us **write** AKAI correctly and the
corresponding **read** path was left as it was. That is worth stating as a
rule rather than fixing twice quietly: **when a writer's unit or law is
corrected, the reader for the same field is part of the change.** Neither of
these would have survived an AKAI -> AKAI round-trip test, which is the same
missing test [§AKAITUNEREAD](AKAITUNEREAD) asks for and is now asked for by two findings.

### Consequence for the octave-stack program

The source attenuates its octave layer by VLOUD1 **-20, -8, -20 units** across
the three key ranges. **CORRECTION, and it is embarrassing in a finding about
units:** an earlier version of this section quoted those figures as decibels.
They are not. At the measured 0.60576 dB per unit they are **-12.1 dB, -4.8 dB
and -12.1 dB**. The defect is unchanged and the proposed fix was already right;
only my description of the magnitude was wrong.

We convert all three at the same level as the unison layer, so the converted
patch carries its octave layer about **12 dB hotter relative to the
fundamental** than the original, on top of that layer being detuned by three
quarters of a semitone instead of transposed by twelve.

### Heard on the bench, 2026-08-23, and it is a SEPARATE symptom from the tune bug

Jan compared source and conversion by ear and reported the difference as being
"in tuning ... and in high frequencies". The tuning half is [§AKAITUNEREAD](AKAITUNEREAD). The
brightness half is most likely **this** defect, and the mechanism is direct: an
octave-up layer is inherently the bright half of the patch, the original holds
it 12 dB down, and we render it at unity. Twelve decibels on the bright half of
a two-layer patch is not a subtle balance change.

That the two bugs produce two distinguishable symptoms is worth noting on its
own. It is also worth noting what did NOT find this: the matrix's brightness
metric was withdrawn on 2026-08-22 for following each machine's noise floor
rather than its sound ([§MATRIXRESULT](MATRIXRESULT)), so the only instrument that has reported
this is a person listening. Not proof of the mechanism — the filter path is a
second candidate and has not been excluded — but the level fault is proven from
the file and predicts the symptom, which the filter path does not yet.

### HARDWARE-CONFIRMED FROM BOTH PANELS, 2026-08-23

Jan read the level fields off the two machines without being told what to
expect, and both halves of this defect are visible on screen:

  * **AKAI:** the +12 keygroups show `loud` settings that are **not 00** —
    the source's per-zone attenuation, present and non-zero.
  * **E4XT:** every per-voice volume reads **`+1`**.

That `+1` is the literal `volume=1.0` constant, displayed. It is the unit error
made visible: the field is decibels with unity at 0, so the reader's "1.0"
reaches the machine as **+1 dB on every voice** — and identically on every
voice, which is the dropped-offset half of the same line. One screen shows both
faults at once.

### Fix

Route the dict's `loudness` through the writer's measured law, inverted, and
default to `0.0` rather than `1.0`:

    volume=z.get('loudness', 0) * 0.60576,

Same caveats as [§AKAITUNEREAD](AKAITUNEREAD): not applied mid-audit, wants a regression test
that fails when reverted, and the level change reaches every AKAI-sourced
conversion.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
