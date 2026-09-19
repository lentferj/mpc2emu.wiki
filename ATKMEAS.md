# §ATKMEAS — the filter-envelope attack, measured at last (2026-08-22)


Third attempt, and the one that worked. s3ked found why the first two could not:
**`ENV2L1` ships at 0**, so the attack stage travels no distance — and a rate over
zero distance takes zero time, whatever `ATTAK2` says. With `ENV2L1` 99,
`SUSTN2` 25 and `DECAY2` 73 set live, and `ATTAK2` left at the disc's 0→72 sweep,
the machine was handed to me and I captured all ten programs, three takes each.

    ATTAK2   t90 raw   minus offset   our law predicts
         0     0.58s          0.00s            0.066s   (we clamp here)
         8     0.60s          0.02s            0.066s
        16     0.60s          0.02s            0.066s
        24     0.60s          0.02s            0.066s
        32     0.60s          0.02s            0.066s
        40     0.62s          0.04s            0.066s
        48     0.64s          0.06s            0.144s
        56     0.68s          0.10s            0.312s
        64     0.76s          0.18s            0.678s
        72     0.92s          0.34s            1.474s

Monotonic across the whole range, three takes each, HF band 2–12 kHz, rise of
~34 dB on every program.

### 1. The field IS live below byte 40 — but only just, at this resolution

Byte 0 reaches t90 **0.04 s sooner** than byte 40. That is real and monotonic,
and it settles the question [§ENV2FLOOR](ENV2FLOOR) asked. **But it is two analysis hops at a
20 ms resolution**, so the low end is barely resolved and bytes 0–32 are
indistinguishable from each other here. The honest form: *the clamp costs about
40 ms of attack range, and how that range is distributed below byte 40 is not
resolved by this measurement.*

### 2. WITHDRAWN — the slope disagreement was an artefact of my own fit

**What this section first said:** that the measured slope was 10.3 bytes per
doubling against the shipped 7.1, and that at byte 72 we over-predict 1.47 s
against a measured 0.34 s, 4.3× out — "large enough to act on".

**Jan asked what to do about it, and checking before acting dissolved it.**

**a) The slope figure was contaminated by unresolved points.** Re-run at 5 ms hop
(4× the resolution) and fit only the well-resolved bytes 40–64:

    20 ms run, 8 points incl. unresolved low bytes    17.7 bytes / doubling
     5 ms run, 4 well-resolved points                  8.3 bytes / doubling
    shipped                                            7.1 bytes / doubling

The two runs disagree with *each other* far more than the better one disagrees
with the shipped law. **Including points where the differences sit at the
resolution limit flattens the fit**, and that is where 10.3 and 17.7 came from.
On the resolved points the slope agrees with the shipped law to **17%**.

**b) Byte 72 is anomalous and was in the fit.** Its rise is 22.6 dB against ~33
on every other program, and its t90 comes out *shorter* than byte 64's, breaking
monotonicity. s3ked flagged its shape as untrustworthy before handing over and
they were right; it should have been excluded from the start.

**c) The prefactor difference is my observable, not the machine.** What remains is
a roughly constant 3.7–5× ratio, which is a prefactor difference — and
[§ENVRATESLOPE](ENVRATESLOPE) established that prefactor differences come from traverse distance
while slope does not. The shipped law is *"times for a FULL 0..99 traverse"*. My
observable is **HF energy reaching 90% of its own rise**, and HF saturates as the
corner climbs, so it reaches 90% well before the envelope reaches level 99.
**I measured a partial traverse of the same curve and compared it to a full one.**

### Conclusion: no code change, and the shipped law is not shown to be wrong

The measurement stands as evidence that **the field is live below byte 40** — that
part is direct and does not depend on any fit. Everything I said about the law
being out by 4.3× does not stand.

### What this measurement does not establish

* **The offset.** `t90 raw` carries ~0.58 s of MIDI-anchor and latency, removed
  by taking byte 0 as instant. If byte 0 is *not* instant, every corrected figure
  shifts and the fitted prefactor moves with it. The slope is unaffected.
* **Resolution.** A 40 ms analysis window cannot resolve differences below about
  20 ms, which is most of the range below byte 40.
* **One session, one operator, one method.** [§ENVRATESLOPE](ENVRATESLOPE) showed a prefactor
  disagreement of 2× between two projects that turned out to be a traverse-
  distance difference. This law should not replace the shipped one until someone
  measures it independently — the slope disagreement is large enough to act on,
  the constant is not.

**No code change yet.** Recorded as a measurement, with the shipped law flagged
rather than replaced.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
