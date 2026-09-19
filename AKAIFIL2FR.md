# §AKAIFIL2FR — the filter-2 corner law, and a premise that was two quantities (2026-09-09)


**Status: OPEN, sweep designed, awaiting bench time.** Procedure:
`docs/re_procedures/akai_fil2fr_corner_law.md`.

**The redesigned ladder then had the same fault in it, one step downstream.**
s3ked warned that mode 0's corner must be compared against §139's *corner*, not
§54's *resonance peak*, or the documented 1.29x gap re-surfaces as a finding.
Checking our shipping law against the ladder showed a second instance of it that
neither of us had named: **`FIL2FR` 95 is above `AKAI_FILTER_LAW_TRUSTED_TO`
(80), so `akai_filfrq_to_hz` answers it from `AKAI_FILTER_MEASURED`, not from
the exponential** — §146 having found filter 1's corner runs 7-23% above its own
law from 84 up. A 95 capture checked against "the law" recovers that filter-1
gap and reads as filter 2 differing. It is also very likely unmeasurable: §146
marks 90-94 marginal and `AKAI_FILTER_SATURATED` is 96.

Dropped 95; ladder is now **30 / 45 / 64 / 72 / 80**, every point inside the
law's trusted range and therefore against one reference. Corners above 80 are a
separate measured table for filter 2, as §146 built for filter 1 — not a law
check.

**Three instances in one evening of one error**, each caught by the session that
was not holding the number: s3ked caught our 2503, we caught their arm step,
and the 95 point was only visible by printing which branch of our own function
each ladder value lands in. The generalisation is stronger than any of them:
**a number carries no record of what it measures, and the session currently
reasoning with it is the one least able to see that.** The cheap defence is
mechanical — before comparing two figures, print where each came from.

`FIL2FR` → Hz gates **both directions** of the AKAI filter-2 work: the mode
enum, sign rule, depths, gain switch and headroom are all settled and none of
them is usable without knowing where the filter sits.

**The premise the sweep was first justified on was wrong, and the way it was
wrong is this project's recurring failure.** I wrote that filter 2 does not
share filter 1's law, because our `FILFRQ` law gives **2503 Hz at byte 80**
where filter 2 measured **~2200**. Both numbers are correct. They name
different quantities:

| | at byte 80 |
|---|---|
| §54 law, fitted to the **resonance peak** | 1892.4 Hz |
| our shipping law (§139, **corner** measured directly) | 2502.7 Hz |
| ratio | **1.323×** |

**Our own writer already documents that gap** — *"§54 fitted this to the
RESONANCE PEAK as an indicator of the corner; their §139 measured the corner
directly and the two disagree by a constant 1.29×, which is open on their
side."* I compared an EQ extremum against a corner law and attributed the
mismatch to filter 2.

**Filter 2's EQ boost extremum matches the resonance-peak law to 1.1 %**
(1872 against 1892) — like for like, since an EQ boost peak *is* a resonance
peak. **Filter 2 may share filter 1's frequency control exactly.**

**And the ~17 % "arm step" is suspect for the same reason.** It was checked
robustly against the width artefact, but that check compared the sharpest point
on each arm — a **notch minimum** against a **peak maximum**. On an asymmetric
response those are not the same quantity either. **The step may be the same
error one level down.**

**So the sweep is now mode 0's −3 dB corner**: unambiguous, directly comparable
to the shipping law, free of both the width dependence and the peak/notch
mismatch — and having no sign, it has no arms, so one ladder replaces two.

**The general form, third instance this session:** two correct numbers, each
right for what it measures, compared as though they measured the same thing.
Re-running either computation confirms it. Only asking *what quantity is this*
separates them.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
