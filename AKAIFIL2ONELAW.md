# §AKAIFIL2ONELAW — there is one tuning law, and it was mode 0's all along (2026-09-10)


**This retires the two-group structure, every per-mode factor, and the per-mode
tuning tables — four nights of ladders.** Every *measurement* survives; only the
interpretation of them as tuning laws is withdrawn.

### The question was wrong, not unresolved

Five "mode exponents" were measured and read as five tuning laws. They were five
**different features** — a corner, a peak, a dip, another peak, a corner — each
sitting at its own multiple of the tuning frequency, **and each measured at
whatever `FLT2Q` that ladder happened to hold**: BP and HP at 0, the EQ arms at
20 and 27.

**The tell was in our own data for a day and neither project read it.** The two
EQ arms are the *same mode* at the *same `FIL2FR`*, differing only in `FLT2Q`,
and their centres diverge **15.4 % by byte 80**. **No tuning law can do that.**
Something about the feature had to be moving — and we shipped separate tables
for the two arms rather than asking what that implied.

Holding `FIL2FR` at 80 and sweeping `FLT2Q` alone:

```
   FLT2Q     BP peak    HP peak    EQ feature
      0      2241.2     3398.4     dip 2523.9
     16      2030.3     2400.9     dip 2191.4
     31      1889.6     1895.5     peak 1877.9
```

**The BP peak slides 16 %, the HP peak 44 %**, both deepening as they go — real
movement, not a shallow-feature artefact.

### At high Q every topology collapses onto one curve

```
   rung 45   BP 161.1   HP 162.6   EQ 161.1   spread 0.91 %
   rung 64   BP 607.9   HP 610.8   EQ 607.9   spread 0.48 %
   rung 80   BP 1889.6  HP 1895.5  EQ 1877.9  spread 0.94 %
```

One exponential fits all nine — refit here as `6.8418 * exp(0.07022 b)` against
s3ked's `6.8437 * exp(0.07021 b)` — worst residual **0.86 %**.

**And its exponent is mode 0's.** 0.04 % from s3ked's four-point mode-0 fit,
**0.48 % from the curve this project actually ships**. A different feature, three
modes none of which is mode 0, captures a day later through a restarted chain.
The prefactor ratio 1.518 is the high-Q peak sitting above the −3 dB corner —
the same relationship filter 1 shows at 1.2886.

**Mode 0 was never the odd one out. It was the law**, and the other four
exponents were measuring how far each feature sits from it.

### What changed in code

`akai_fil2fr_mode_to_hz` returns the mode-0 curve for **every** mode. The
per-mode tables stay as data — they are real measurements of a specific feature
at a specific `FLT2Q`, and remain correct for that — but they no longer stand in
for tuning. A caller decoding a non-lowpass mode now gets
`AKAI_FIL2FR_FEATURE_OFFSET_UNMODELLED`, because the audible feature sits at a
`FLT2Q`-dependent offset nothing here models.

### The shape of the mistake

**Four ladders, four sections, and a night of corrections bought what one
afternoon of holding `FIL2FR` still would have shown.** Every ladder varied
`FIL2FR` and held `FLT2Q` fixed — at a *different* fixed value each time — so the
one variable that moved the answer was the one never swept. **A parameter held
constant across an experiment is invisible to it, and a parameter held at
different constants across several experiments is worse than invisible: it looks
like structure.**

The corrective question was available at every stage and is embarrassingly
cheap: *what else differs between these measurements besides the thing I am
comparing?* It is the same question that dissolved the three "independent"
observations taken inside one filter knee, one level up.

### What is NOT withdrawn, and why

[§AKAIFIL2MODES](AKAIFIL2MODES)'s "mode 0 alone flattens at the bottom" **no longer follows from
its own argument** — mode 0 was the only mode whose law came from a low-`FLT2Q`
corner over the bottom of the range, so the flattening may be the same
feature-offset effect.

It stands for a different reason: the mode-0 ladder was **referenced against the
same program bypassed**, so a feature inside the filter's own response cannot
move it, and the bend is a per-rung deviation no constant offset could produce.
**That argument was made about a different challenge and survives this one
unchanged** — which is the value of an argument that does not depend on the
conclusion it was built to defend.

Testing it properly needs high-`FLT2Q` points below rung 45, and nothing on the
resident volumes reaches there.


### Two implementations agreeing is not two measurements agreeing

Our refit of the nine points came out at `6.8418 * exp(0.07022 b)` against
s3ked's `6.8437 * exp(0.07021 b)` — 0.03 % in the prefactor, 0.01 % in the
exponent. **That is not confirmation of the measurement.** It is two
implementations of the same least-squares over the same nine numbers, and it
would agree just as closely if all nine were wrong.

What it *does* rule out is a transcription slip between the two projects, which
is worth something and is exactly as much as it is worth. **The distinction
matters because agreement at four decimal places reads as strong evidence and
here carries almost none** — the same shape as two projects independently
choosing 1/6-octave smoothing, where the shared convention did the agreeing.

### Encoding an anomaly as a feature is not a failure to notice

s3ked's formulation, and it is the part of this episode worth keeping:

> Encoding an anomaly as a feature is not a failure to notice — it is noticing
> and then spending effort to make the anomaly fit. That costs more than
> ignoring it would have, which is why it does not feel like an error while you
> are doing it.

The two EQ arms diverging 15.4 % was unambiguous, sat in both trees for a day,
and **we responded by building separate tables for the two arms** — writing
code, tests and documentation to accommodate a fact that refuted the model those
tables belonged to. The effort spent is what made it feel like progress.

**And the spurious structure had every property a real finding has.** It
reproduced across two independent trees, survived refits, and *sharpened* when
the fitting ranges were matched — **the correction that should have tested it
polished it instead.** Nothing about the shape of the result was going to expose
it. Only holding `FIL2FR` still did.


### The highpass bump is the resonance, and the data was already in hand

Filed as an open bench item on 2026-09-09; **resolved the next morning at zero
bench cost**, because the `FLT2Q` sweep run to settle a different question had
already covered mode 2 at `FIL2FR` 80:

```
   FLT2Q      peak        amplitude
      0     3398.4 Hz      +0.28 dB
     16     2400.9         +1.98
     31     1895.5        +20.13
```

It strengthens monotonically and **descends onto f0** — 1895.5 against the
1889.6 the bandpass gives at the same rung. So the weak +1.1 dB feature sitting
at ~3.8× the corner at `FLT2Q` 0 is a barely-excited, high-sitting resonance.
Not *resonance or structural*: resonance.

**The cost of that open item was never bench time. It was nobody asking two
results in hand about each other** — the sweep and the bump were written up
hours apart, by the same session, in the same document.

### And the correction to the one item that still matters

Testing mode 0's bottom-end bend by capturing **one** mode at rungs 30 and 37
would not work: high-Q convergence onto f0 is verified at rungs 45, 64 and 80
**only**. A single mode departing from the law down there could be the bend
being real, or the modes simply not converging at the bottom — indistinguishable.

**Capturing all three modes at both rungs makes convergence a check inside the
experiment rather than an assumption carried into it.** Nine captures.

That is the four-ladder failure again, one level up: **a condition assumed
constant because it was constant everywhere it had been looked at.** The
difference this time is that it was caught while designing rather than after
shipping — which is the whole return on having written the earlier one down.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
