# §E4BNULL — the E4XT half of MX9 is a confirmed null, and the near-miss inside it


**Measured by `eosed`, 2026-09-06.** MATRIX5 → MATRIX6, eleven programs, refit
pipeline on both sides, matched by program name.

    P001  0.31     P007  0.01
    P003  0.92     P008  0.05
    P004  0.02     P009  0.08
    P005  0.03     P010  0.11
    P006  0.04     P000  floored both

**Nothing over 1 dB**, and the largest (0.92) is the row that moved 0.96 between
MATRIX4 and MATRIX5 — a known-variable row, not a MATRIX6 effect. The drum kit
is unchanged across all sixteen keys: **worst 0.05 dB, median 0.02.**

**This was the predicted outcome and that is what makes it useful.** The E4B
path was touched only by the XPM sparse-layer fix, whose effect on E4B/AKAI is
audibly neutral — same samples on the same keys, only the voice assignment
swapped, all voices carrying identical parameters. `P006` at **0.04 dB**
confirms by measurement what had been an argument.

### The near-miss, which is the reusable part

On the `early` window the same captures read:

    drum key 37   -82.4 -> -50.9   +31.5 dB   0/5 -> 5/5 cells
    drum key 45   -84.7 -> -68.1   +16.6 dB   0/5 -> 3/5

**+31.5 dB, on short percussive samples, in the direction of a prediction this
side had made and withdrawn.** It was written up as a finding before being
caught.

It is a window artefact. Same captures, other observables:

    key 37   attack -39.4 -> -40.7    full -50.9 -> -50.8    peak -24.1 -> -24.3
             early  -82.4 -> -50.9

**Peak, attack and full identical; only `early` moves.** The samples are
55-80 ms and the `early` window opens at 100 ms, so it contains only tail; the
anchors differ by 50 ms between builds, which decides whether the window
catches the last of a decay or none of it.

**Same captures, two observables, 31.47 dB and 0.02 dB.** This is §88 recurring
in the same drum kit on the same short samples one day later.

### Why it was caught, and it was not vigilance

`eosed`'s own account, and it is the right one: **peak and full were sitting in
the same file, so the disagreement was visible.** Vigilance fails on the day the
number is what you hoped for — and this number matched a withdrawn prediction,
which is the hardest case, because both ends want it to be true. A second
observable beside the first fails only if you delete it.

**So: emit several windows even when one of them is "the" measurement.** That
choice has now paid twice.

### Drum key 42 — RESOLVED, and it is not a defect

Reproducible across MATRIX4/5/6, and `eosed` settled it in three minutes on an
already-loaded machine. **The sample is a trap riser.**

Voice parameters excluded first: key 42 shares voice 0 with eight keys that are
NOT delayed, and that voice carries `E4_VOICE_DELAY` 0 ms, `START_OFFSET` 0 and
an instant amp envelope — so no voice parameter can single it out. Its zone is
the only SFX sample in the voice.

Then measured, 6 s note, 50 ms bins, against two kicks in the same voice through
the identical path:

    key 42 (SFX)   -69 -69 -57 -55 -54 -49 -55 -48 -48 -48 -39 …  peak -33.3 @ 2.48 s
    key 40 (kick)  -35 -52 -85 -84 -85 -84 -85 -77 -81 -85 -86 …  peak -32.6 @ 0.08 s
    key 44 (kick)  -36 -36 -37 -38 -38 -38 -39 -40 -81 -84 -84 …  peak -35.7 @ 0.03 s

**It is not silence-then-hit.** It is audible in the first 30 ms bin at −69 dB
and climbs continuously for two and a half seconds. There is no leading silence
to trim and nothing wrong at source: the energy arrives late because the sound
arrives late.

**So the `REALLY DELAYED` verdict was right for the right reason** — the
discriminator (attack-minus-early below −6 dB means the sound is rising rather
than the fit being wrong) did its job on the single instance out of thirty-three
corrected anchors where the answer was "the material".

### A regression pair must share a gain generation

`eosed`'s caveat, and it is the one that actually bites: **capture the BEFORE
immediately before the change, in the same session — never from an archive.**
`CAPTURES.md` tracks three E4XT gain generations precisely because a bench
change between two captures silently voids every level comparison across it,
and one such boundary cost a withdrawn "+15 dB converter regression".

**Corollary for cross-session comparisons that cannot be avoided:** trust
CATEGORICAL results (a key going from absent to present) and distrust small
level deltas. A categorical change survives a gain-generation boundary; a 1 dB
difference does not.


---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
