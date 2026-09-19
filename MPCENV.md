# §MPCENV — MPC 3 envelope times, measured (SETTLED 2026-08-03, hardware)


```
t(v) = 0.001005 * e^(10.3022 v)   seconds     v = the stored 0-1 value
range: 1.00 ms .. 30.0 s
```

### Measurement

Two discoveries made this cheap. **The MPC's data dial is detented, and its
clicks are exactly the `n/127` steps** — so knob positions are addressable by
counting clicks, for any parameter. And **the firmware displays envelope times
in milliseconds**, so the mapping can largely be *read* rather than measured.

| clicks | UI | fitted | err |
|--------|----|--------|-----|
| 16 | 3.7 ms | 3.7 | −0.56% |
| 32 | 13.4 ms | 13.5 | +0.54% |
| 64 | 180.4 ms | 180.6 | +0.13% |
| 96 | 2.420 s | 2.422 | +0.08% |
| 127 | 30.0 s | 29.94 | −0.19% |

Knob 96 was predicted before measurement (+0.08%). Max residual **0.56% across
four orders of magnitude**.

**Attack, Decay and Release were each read at 32 clicks and all give 13.4 ms**,
and Decay and Release both max at 30 s — so one curve covers every segment, as
before. Hold and Delay are *assumed* to match; they were not measured.

### The displayed number is the time to SILENCE

Confirmed acoustically at both ends. At 2.42 s the output is −56 dB and in the
noise floor immediately after; −40 dB arrives at 2.362 s.

**A trap worth recording:** the same check at 13.4 ms first suggested the UI
meant the −20 dB point. That was an artefact of smoothing the analysis with a
3 ms window over a 13 ms decay — 23% of the event, which drags every crossing
later. At 2.42 s the same smoothing is 2% and the answer changes. *Match the
analysis window to the timescale, or the measurement invents a convention that
is not there.*

### The decay shape is not exponential

| t | measured | linear-amplitude model |
|---|----------|------------------------|
| 0.5 s | −2.3 dB | −2.0 dB |
| 1.0 s | −7.1 dB | −4.6 dB |
| 1.5 s | −13.0 dB | −8.4 dB |
| 2.0 s | −22.1 dB | −15.2 dB |

It falls faster than linear — roughly **amplitude ∝ (1 − t/T)^1.5**. EOS
envelopes are built from exponential segments, so matching the total time gets
the length right while the middle of the curve sits a few dB high. Not
corrected; recorded so the residual is known rather than mysterious.

### What it replaces

Ours (`0.00079·e^(9.78v)`, max 14 s) ran **0.47×** at the top; CWM's
(`0.001·e^(11.513v)`, max 100 s) ran **3.33×**. The truth sits between them:
CWM had essentially the right prefactor (0.001 vs 0.001005) with far too steep
an exponent, we had the better exponent with less than half the range. Neither
was salvageable by adjusting one constant.

`_xpm_env_to_seconds()` now takes an `mpc3=` flag and keeps both sets of
constants — the 2.x curve was itself hardware-measured (on an MPC One running
2.x) and there is no evidence it is wrong for 2.x programs, only that 3.x
differs.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
