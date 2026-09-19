# §NOISESRC — building a measuring instrument, and rejecting two versions of it (2026-08-22)


[§ENV2FLOOR](ENV2FLOOR) asked whether `ATTAK2` below 40 attacks faster. s3ked first answered
qualitatively — the field is live below 40 — **and then withdrew the load-bearing
half of it themselves (see [§ENV2FLOOR](ENV2FLOOR)'s own correction below)**. What follows is
about the instrument, and stands regardless:

**The FILTERTOP Schroeder complex cannot support a time-resolved measurement.**
Schroeder phase spreads each period's energy into a chirp — that is exactly what
buys its 4.2 dB crest factor — so the short-time spectrum sweeps *within every
period*. On a 5 ms window they measured the centroid swinging 300–5000 Hz at the
source's own 25 Hz period, which is the source, not the filter. Widening the
window to one full period suppresses it and destroys the resolution the question
needs. The source is right for the steady-state corner (§146 depended on it) and
wrong for a rise time. That is not a fault in it.

A rise-time measurement needs a source whose **short-time** spectrum is constant.

### Two rejected constructions, both measured rather than argued

Pink was the obvious choice — equal energy per octave reads more stably on a log
measure, and these are bass programs. It failed twice:

    Voss-McCartney octave summing   centroid  403..5842 Hz   63.1% spread
    1/sqrt(f) spectral shaping      centroid  197..4053 Hz   78.4% spread
    white noise                     centroid 8764..12715 Hz    7.5% spread

(5 ms window — the resolution the question needs.)

The second construction is stationary **by construction** in the frequency
domain and still failed, which is the tell that the generator was not the fault.
**Pink concentrates its energy below what a 5 ms window can resolve**: too few
cycles of the low end fit in the window, so the band carrying most of the energy
lands differently every time. That is a property of pink noise against a short
window, not of an implementation — and it is the same failure as the Schroeder
complex, reached by a different route.

Had the source been shipped unmeasured, it would have carried into the AKAI
measurement exactly the defect that measurement was built to escape.

### What was built

`tests/re_banks/gen_akai_noise_disc.py` → volume `TC10 Noise`, PRGNUM 50/51,
0.71 MB. Two **independent white draws** rather than white plus pink: a second
source earns its place by catching detector error — if two draws of the same
process disagree, the fault is the detector — and a second *white* draw does
that without reintroducing what is being escaped.

Filter open, no envelope, full key range, 4 s looped, deterministic seeds so a
later run is comparable. Nothing imposed that the measuring session would have
to undo over SysEx.

### The E4XT companion, and the caveat that shaped it

`tests/re_banks/gen_e4xt_noise_bank.py` builds the same source for the E4XT.
eosed's caveat drove the design: **the E4XT resamples at any key but the root**,
which transposes the noise, tilts its spectrum and moves its band limit — so a
source verified flat *as a file* is not necessarily flat at the output.

Rather than measure around that, the preset carries **one zone per measurement
note**, each with `root_key` equal to the single key it covers (57, 69, 79).
Playback ratio is exactly 1.0 at every one, so nothing is resampled at any note
in the set and the file-side verification stays valid at the output. Adding a
note to the campaign means adding a zone, not reasoning about transposition.

12 s, looped, constant level at −6 dBFS (headroom for resonance — a source at
full scale clips the moment anything peaks, and a clipped measurement looks like
a flat one), filter open, no filter envelope, amp envelope instant-on and
holding. Two independent draws, as on the AKAI side.

`tests/re_banks/verify_noise_source.py` is the check itself, factored out so it
can be run **on a capture rather than only on a file** — which is the point
eosed made and the one that matters. File side: 7.7% and 7.8% at a 5 ms window,
the two draws agreeing, which is the control working.

### The general rule

**Verify a measuring instrument against the property it exists to provide,
before using it.** Three sources have now failed this project on stationarity —
Schroeder, and pink twice — and each failure was cheap to detect and expensive
to discover downstream. The check is one measurement of the source alone.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
