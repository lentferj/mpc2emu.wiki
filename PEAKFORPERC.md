# §PEAKFORPERC — windowed RMS is not a level statistic on percussive material


**Status:** established 2026-09-04 with both sides through one pipeline.

[§DRUMKEYFOLLOW](DRUMKEYFOLLOW) recorded a 63 dB swing in the drum probe's `keyfollow` (9.5 dB
against 72.5 dB) produced by changing only our own analysis, and attributed it
to comparing OUR analysis of the source against EOSED'S analysis of the
conversion — two pipelines placing windows independently.

**That attribution was wrong, and running both sides through one pipeline is
what showed it.** With identical onset detection, floor estimator, windows and
anchor prior on both sides, the swing is undiminished:

    drum probe keyfollow   window = peak    9.47 dB
                           window = early  72.62 dB

**So the variable is the WINDOW, not the pipeline.** `early` is 0.10-0.40 s
after onset. On a fast transient most of the energy is gone before it opens, so
what it measures is dominated by exactly where the window landed — and the
onset placement legitimately differs between a source sample and its conversion
because their attacks differ. `peak` over the whole note has no such
dependence: it finds the maximum wherever it falls.

**Rule: on percussive material, score levels on `peak`.** The windows remain
valuable as ENVELOPE diagnostics — the shape across attack/early/mid/full is
real information about decay fidelity — but they are not level statistics
there. On sustained material either works and the windows are more sensitive.

**With `peak`, the drum probe becomes measurable**: confidence **0.751**
("warn"), dominated by `vel_key_spread` at 0.248 rather than by anything
saturating. The `keyfollow` suppression for kits ([§DRUMKEYFOLLOW](DRUMKEYFOLLOW)) is doing its
job — 9.47 dB of apparent key-follow on 16 unrelated sounds is measurement
scatter, not a converter fault, and the converter provably writes an identical
level to all 16 zones.

**Also settled, and it removes a phantom constant.** Our fitted "rig offset" of
1.535 s is not a latency: `hw.LEAD_IN` is **1.500 s**, so the real
MIDI-to-audio lag is **35 ms**. eosed's is **10 ms** measured through our
pipeline against their 1.20 s commanded lead-in. Both of us had fitted a
constant we already knew and read the good agreement as confirmation of the
method. Where the schedule is known, the prior is a commanded number and the
fit only checks arithmetic — it says nothing new about the machine.

**And k2kremote's 24-118 ms velocity-dependent lag is a property of THRESHOLD
DETECTION, not of any rig** (eosed's measurement: an energy-maximising comb
gives +0.0160 ms per velocity unit, i.e. 2.0 ms across v1..v127, against an
80 ms window). A threshold detector fires later for a quiet note by
construction, because the note takes longer to cross a fixed line. A comb has
no line to cross. The fix is the estimator, not a per-velocity calibration.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
