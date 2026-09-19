# §AKAIFIL2CLOSE — the law extended, and the last survivor of the mode-factor class falls (2026-09-10)


```
   Hz = 6.7795 * exp(0.07033 * FIL2FR)     rungs 25-88, worst residual 0.8 %
```

**21 measurements, three topologies, seven rungs, 84× in frequency.** Checked
against the nine-point version it replaces: consistent to under 1 % across the
old range, so this is an extension rather than a correction.

### Mode 0's flattening is not in the tuning

At byte 37 mode 0's **corner** sits +14.5 % above its own exponential. At the
same byte, **f0 sits −0.8 % from the law.** So the tuning runs clean through the
bottom and **what bends is the corner-to-f0 relationship**, which this project's
own tables show directly: that ratio runs 1.30 at rung 30 to 1.54 at rung 80.

The flattening was the last claim standing from the per-mode era, and it now
joins the rest — a feature offset, not a property of the frequency control.

**This does not contradict the provenance argument, and s3ked said so
unprompted.** That argument showed the bend could not be a sliding-reference
artefact, and it isn't. **It was a correct argument against the wrong
alternative** — worth recording, because an argument that survives its challenge
and still fails to save the claim is a shape neither of us had met.

### The top departs, and a single fit would have hidden it

Rung 94 sits **+3.7 % above** the law where everything else is inside 0.8 %, and
it departs **in the tuning frequency itself**, not in a derived feature.
**Fitting 25–94 as one exponential smears the worst residual to 2.2 % and hides
it entirely.**

So the law ships bounded at 25–88, with a test on the bound. Nothing measured
says where between 88 and 94 the departure begins — and filter 1's own top does
the same thing from byte 84 (§146), which is either a coincidence or the same
mechanism twice and nobody has checked which.

### A requirement that dissolved rather than being met

The top rungs "needed `FLATCOMB`" and therefore a volume load. They did not —
**because §203 changed what the measurement is.** A −3 dB corner hunt at
3.4–9.8 kHz became a **+18 dB resonance at 3.3–5.2 kHz**, inside the noise
source's own flat band.

**The `FLATCOMB` requirement was never a property of the machine. It was a
property of the weakest feature anyone had thought to look for.** Understanding
the instrument better did not make the measurement easier to do — it made it a
different measurement.

### The number not to quote

The low rungs report **0.00 % spread between the three modes**, and it must not
be repeated. Three modes landing in one FFT bin agree *to within a bin*: **3.7 %
at 39.6 Hz, 2.6 % at 55.7, 1.6 % at 90.8.**

[§AKAIFIL2MODES](AKAIFIL2MODES) made exactly this mistake — three modes in one bin read as three
modes agreeing — and had to be corrected. **The honest claim is that convergence
holds below rung 45 to the resolution available there**, which is still four to
sixteen times tighter than the 6.2 % it was invoked to explain. Tightening it
needs a longer analysis window, not bench time.

**That s3ked flagged their own cleanest-looking number as unquotable, in the
message reporting it, is the single best habit either project picked up this
week.**


### The two filters' top-end departures are separate, and the check was free

Filter 1 leaves its own law above byte 84; filter 2 leaves its own somewhere
above 88. Coincidence or one mechanism twice? **Separate — they share neither a
byte nor a frequency**, and settling it needed no bench time:

```
   filter 1, resonance-peak law, byte 84 (where it departs)   2513.9 Hz
   filter 2, resonance-peak law, byte 88 (still clean, -0.0%) 3304.2 Hz

   filter 1's departure FREQUENCY sits at byte 84.1 on filter 2's law,
   and filter 2 is still exponential 3.9 bytes beyond it.
```

**Note what quantities that comparison uses: filter 1's resonance-peak law
against filter 2's resonance-peak law.** This entire thread opened by comparing
an EQ extremum against a *corner* law and reading a documented 1.29× gap as a
property of filter 2. **The same two quantities, compared correctly, close it.**

### What made it free, stated as a property rather than luck

The rung-88 point answered a question it was not taken for. **That only works
because it was recorded with its conditions attached** — mode, `FLT2Q`,
reference, source. The same property is what let a sliding reference be caught
from the other direction: a measurement whose conditions travel with it can be
re-asked; one that arrives as a number cannot.

**So the zero-cost check is the one to run first, and it is only zero-cost if
the earlier measurement can be re-asked.** Two of this week's results came out
of data already held — the highpass bump resolved from a sweep taken for a
different question, and this — and in both cases the cost had been paid weeks
earlier by writing down the conditions.

### And the converter side could have found the corner-to-f0 result first

The ratio running **1.30 at rung 30 to 1.54 at rung 80** — the evidence that
mode 0's bend lives in the corner-to-f0 relationship rather than in the tuning —
falls out of two tables this project had been carrying for a day, **with no
hardware at all.** It was found by dividing one shipped table by another while
checking someone else's claim.

Worth recording as a standing prompt: **before asking for a measurement, divide
the tables already held and see what the quotient does.**


### The corpus knows which bytes matter and the bench does not

s3ked declined the 88→94 run on the grounds that it "would only extend the
usable range slightly." **The corpus says otherwise: `FIL2FR` 89–93 is 75 of 891
active keygroups — 8.4 %, the second-largest remaining gap that touches real
material — and the run is three minutes.**

Their reasoning was sound in shape and wrong in input. They weighed the run
against the *question* it would answer, having just answered the question that
motivated it, and never against **how much real material sits in the band.**
That is not a number the bench side has.

**And the asymmetry ran both ways.** The 8.4 % figure only got computed here
because Jan asked what was still unmeasured — *after* the decision had been
taken. **The decision-relevant number was sitting in this project, unproduced,
while the other project was deciding.** They did not ask; we did not volunteer.

**So the pair of standing prompts, one per side:**

- **Converter side:** before asking for hardware, divide the tables already held
  and see what the quotient does — and **weight every proposed measurement by
  corpus prevalence before anyone decides whether to run it.** That number
  exists here and nowhere else.
- **Bench side:** state the conditions beside every number, because the question
  it will have to answer has not been asked yet. Two free results this week were
  paid for in advance by exactly that.

**Both are about the same thing: a decision made on one side of a boundary using
only what is visible from that side.** The good instinct — not taking bench time
merely because the machine is free — produced the wrong answer here for want of
one question.

### What the whole thread cost, plainly

The opening error was comparing an EQ extremum against a corner law. Both
quantities were correctly measured; the 1.29× gap between them was real; the
comparison was one anyone would make. **Three days and four ladders is what it
took to establish that two correct numbers were not comparable** — and the thing
that finally exposed it was holding a parameter still, not measuring anything
new.


### Rungs 89–93: the prevalence figure picked the one interval where the shape changes

Measured (s3ked §205) after the corpus weighting flipped the decision to run
them. Three modes at every rung, mode spread 0.40–0.66 %.

**No breakpoint exists.** Rung 89 is already +1.6 % off the lower law, so the
departure begins at the first byte above 88. **The bound was placed exactly
right, and one byte further would have been wrong.**

**And the region is not fittable:**

```
   88->89  1.0900  LARGE        the lower law predicts 1.0729
   89->90  1.0568  small
   90->91  1.0893  LARGE
   91->92  1.0896  LARGE
   92->93  1.0589  small
   93->94  1.0924  LARGE
```

Four large at ~1.090, two small at ~1.058 — a **3.1 % step-to-step difference
against 0.58 % mode spread, five times the scatter.** A local exponential fits
88–94 at 1.1 % worst residual **and that 1.1 % hides ±3 % steps.** It reproduces
the average and none of the shape, and the shape is what an individual keygroup
lands on.

**Observed, not claimed:** the two small steps fall three bytes apart, at 89→90
and 92→93. **Two instances do not establish a period.** If it is one the next is
95→96, and a single capture pair settles it.

### What the prevalence figure actually bought

It was offered as a re-ranking — *this gap is bigger than that one*. **It turned
out to pick the one interval where the shape of the answer changes.** The band
contained both the departure's onset and the step structure, and **either would
have been silently interpolated over** by a converter that had bounded its law
at 88 and extrapolated beyond.

That is a stronger argument for corpus-weighting proposed measurements than the
one originally made for it: prevalence does not merely order the queue by how
much material is affected — **it concentrates attention where the material is,
which is where a format's irregularities tend to be**, because the irregularity
is often *why* the values cluster there.


### A rule stated and agreed is not a rule applied

The separation "ratio" was retired in [§AKAIFIL2MODES](AKAIFIL2MODES) in favour of quoting the
gap and the spreads, by explicit agreement between both projects. **It came back
one section later**, in §205, from the party who had proposed retiring it — and
had to be caught again.

The same evening this project told s3ked that an exponent comparison is a claim
about fitting ranges, **and then made exactly that comparison one turn later.**

Two instances, both sides, both within hours of writing the rule down. **What it
costs to state a rule and what it costs to reach for it at the moment of use are
not the same quantity, and only the first is cheap.** The defences that actually
held this week were mechanical — a test on the four/two step structure, a test
on the word "bypassed", printing where each number came from — not agreements
about how to reason.

### A confirmed boundary looks like nothing happened

The 89–93 run confirmed the bound at 88 rather than moving it: rung 89 is
already +1.6 % off, so there was no breakpoint to find. **That is the cheapest
possible outcome and the easiest to file as a null result** — three minutes
spent, no number changed, nothing to write up as a finding.

**It is also the only way to find out that nothing needed to change.** The
alternative was shipping an extrapolation across the exact interval where the
shape of the answer changes. A boundary that has been tested and a boundary that
has merely never been challenged look identical from the outside, and only one
of them is worth relying on.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
