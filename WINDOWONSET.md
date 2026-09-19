# §WINDOWONSET — a 5 ms anchor shift can cost 1.8 dB at the start of a note


**Status: measured, and the cross-session bound is restored by removing the
window trim.**

A cross-session comparison showed one cell of thirty differing by **2.50 dB**
while the other 29 agreed to 0.07. The first hypothesis was per-note randomness —
round robin or a crossfade-random parameter. **A repeat-trigger test refuted it:
ten identical notes in one capture gave a full-window level constant to 0.01 dB.**
The instrument is deterministic; the measurement was not.

    the same note, two sessions
                      0-0.02 s              0.02-1.15 s     0-1.20 s
        morning   rms -84.80  peak    8       -44.69          -44.95
        tonight   rms -31.78  peak 2412       -47.19          -45.37

**In one capture the attack falls inside the first 20 ms and in the other just
after it.** A 5 ms difference in anchor walked a slap-bass transient across the
opening edge of the analysis window. That transient carries most of the note —
peak 2413 against 820 for the body — so excluding it costs 1.8 dB.

Dropping the lead-in trim: **max |diff| 2.50 → 0.42 dB, sd 0.450 → 0.076, cells
over 1 dB 1 → 0.** The cross-session bound then holds on all three banks with
nothing over 1 dB.

**This is §95 at the other end of the note.** There, a window edge inside a
percussive DECAY manufactured 31 dB out of ±50 ms of anchor jitter. Here, a
window edge at the ONSET costs 1.8 dB out of 5 ms. **The lead-in trim exists to
skip the note-on edge, and on percussive material the first 20 ms IS the sound.**

**What survives a window-edge error and what does not:** a two-arm comparison
survives it, because the same trim applies to both arms — the trim result moved
only 12.06 → 12.00. A reproducibility bound does not, because the two sessions
differ in exactly the quantity the trim is sensitive to.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
