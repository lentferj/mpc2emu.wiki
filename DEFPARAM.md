# §DEFPARAM — six definitional parameters, all inside tooling adopted to make two sides comparable (2026-09-11)


Not a bug report. A list, because the same failure happened six times in one day
and sharing one analyser prevented none of them.

**Sharing an implementation fixes the arithmetic and leaves every naming and
reference choice untouched, and that is where all six lived.**

| # | parameter | how it bit |
|---|---|---|
| 1 | **`hold`** | `measure.py`'s `--hold` help promised it was recorded in the features file "so takes at different holds can never be compared by accident". It was not written. Every HOLD 2.0 and 6.0 file was indistinguishable on the one parameter the campaign changed. |
| 2 | **`attack_ms` vs `t_peak_ms`** | Two attack numbers out of one trusted function, a second apart on the same preset. The *agreeing* one was the wrong one — 0.27 s apart against 0.88 s. Caught only because s3ked asked which field before concluding. |
| 3 | **offset origin** | One side's trajectory offsets ran from the onset, the other's from each note's own peak. With a 206 ms peak spread, "+0.00" landed after the peak on half the notes. |
| 4 | **interpolation rule** | A rate ladder quoted linearly and logarithmically interchangeably; 0.4 s apart over the widest gap. |
| 5 | **level law** | The amp **sustain** byte is dB-law; the attack **segment-level** byte is linear. Reading the attack level through the dB law gives 58688%. |
| 6 | **smoothing width** | The last to be found and the only one implicit on *both* sides. A "+7% above the ladder" result spans **0.935 to 1.069** as the envelope smoothing runs 5 ms to 1 s. Withdrawn once stated. |

**The rule that came out of it (eosed's wording):** *the fix is to state the
detector, not to find an unbiased one.* There may not be an unbiased one; a stated
one cancels when both sides use it. **Fixed at 5 ms** across this project's
tooling — chosen because `gridfeat` and `measure.py` already do that, so nothing
recomputes, not because 5 ms is right.

### And a corollary: `t_peak` fails at BOTH ends

`t_peak` is an argmax, so it needs the signal to have a located maximum.

- **On decaying material** the sample's fall pulls the product's peak *earlier*
  than the envelope's knee. Measured: a 3.43 s attack read as 2.92 s.
- **On perfectly steady material it has nowhere to sit.** A linear ramp into a
  flat hold rises and then is constant; the argmax lands wherever noise peaks,
  **anywhere in the plateau**. Scatter is of order the plateau length.

The second case was designed into `ATKCAL` by accident: the material was built
*constant* to remove the first bias, and removing the contour removed the feature
that gives an argmax a location. **Its analysis rule is therefore a threshold
crossing, and it is written into the generator** (`~/temp/build_atkcal.py`) rather
than carried in a message — smooth at 5 ms, reference = median of the last 2.0 s,
report first reach of reference − 0.1 dB.

**Do not generalise that rule.** "First reach of 99% of a late-window median"
collapsed a genuinely-late peak from 5.99 s to 2.41 s on *drifting* material,
because 99% of a late reference is crossed during the ramp when the plateau falls.
It is safe on material that is steady by construction and nowhere else.

### Two failure modes that look alike and are not

Worth separating, because only one of them has a cheap fix.

**Not looking at a population you can see.** A corpus figure taken off 6 of 64
disc images; every AKAI prevalence number that followed was from 9% of the
material. The fix is to check the denominator, and nothing about the situation
prompts you to.

**Not asking a session that is holding the answer.** 2026-09-11: a peer's message
carried a quarter-second table for one note. A shape figure computed from it
(`t50/t90` 0.797, "≈ t^2.6") went into a tracked document. They had all five
notes — median 0.765, that note the lowest of the five, and their five notes span
exponents **1.66–2.36**, so `t^2.6` was **outside the range their own data
supported**.

**This one only exists when two sessions work one problem, and the fix is a single
question.** *Do you have the other notes?* It is cheaper than any of the
verification disciplines in this file and it is the one nobody thinks to apply,
because a number arriving from a peer feels like a result rather than like a
sample.

**The defence that held: state conclusions from measured points, not fitted
parameters.** The restatement — 3.44× slower to 10% of level, 1.39× to half, half
level 0.48 s late — came from two columns of one table and reproduced exactly on
the holder's side. **A fitted parameter has freedom that two measured points do
not**, so it can sit outside the data's range while looking more precise than the
thing it was derived from.

### Where the day's two real defects actually came from

Worth recording because it contradicts the obvious reading. Nine claims were
refuted across two sessions on 2026-09-11 — a comb mechanism, chorus, the
`DECAY1` explanation, a plateau-ripple bias, a layer-structure claim, an
E4XT-specific instability, a "+7% above the ladder" flag, a repeat-pair window
rule, and a "no second series" measured on the wrong side of the fundamental.

**Neither of the two real defects came from a surviving hypothesis. Both came out
of a dying one** (eosed's observation):

- The **130-of-130 attack-reader bug** fell out of a peer reading one envelope
  segment wrongly. Correcting that sent them to the device, the device showed a
  two-segment attack, and the two-segment attack showed our reader had been wrong
  on every attacked voice in the corpus.
- The **board silently merging two filter shapes** fell out of suppressing a
  warning. Having been burned, the next step was to read *every* warning a build
  emits — which surfaced 31 diagnostics whose own guard forbids them firing.

**So the practice is: when a claim dies, chase the wreckage rather than dropping
it.** A refuted hypothesis has usually moved something — a measurement taken, a
field read, a structure inspected — and that residue is where the findings were,
both times. Dropping a dead claim cleanly is the tidy move and it would have cost
both defects.

### A correction is a claim, and a correction of someone's OWN error is the hardest to refuse

2026-09-11, and it is not covered by any of the seven definitional instances above.

A diagnosis was sent to a peer saying their memory reading was wrong and the
machine's RAM had been cleared. **It was arithmetically wrong** — it compared a
reported `5542 kB used` against source-bank file sizes of 6.3–15.3 MB, when only
the samples a preset *references* load. The eight resident presets reference
3,510 kB, so the figure meant RAM was **full**.

**The peer accepted it in writing, twice, and wrote a confession to a mistake they
had not made** — *"the catalog answers is the NAME there, not is the SOUND there,
and I treated the first as the second twice"* — then repeated it onward. Both
sessions had spent the day refusing numbers, mechanisms, detectors and denominators
on much thinner grounds.

**The asymmetry is the point: a plausible claim about one's own error is harder to
push back on than a plausible claim about the world.** Scepticism was applied all
day to everything except an accusation of self-misreading.

**Two operative rules, and the second is the one that matters more:**

1. **Check a correction's arithmetic with the same suspicion as the arithmetic it
   corrects.** Being framed as "you misread X" is not evidence.
2. **When a diagnosis is retracted, retract anything GENERALISED from it in the same
   motion.** A wrong figure gets fixed when someone re-runs the command; **a wrong
   *rule* propagates into other work.** The rule here would have taught future
   sessions to distrust a reading that was correct.

**And the corollary for whoever issues the correction:** state the arithmetic
explicitly, so the recipient can check it. A correction delivered as a conclusion
rather than as a calculation removes the recipient's ability to refuse it.

**What actually settled it was knowing the machine, not the data:** "if it lists
presets, they have been loaded after a power cycle" (Jan). One sentence disposed of
both the diagnosis and the rule built on it.

### Restoring a file with `mv` can leave stale bytecode that Python trusts

Practical, and it bit the verification method rather than the code.

The revert-check used all day is: save the file, break the fix, confirm the test
fails, restore, re-run. **Restoring with `mv backup original` preserves the
BACKUP's mtime** — which can be older than the `.pyc` compiled from the broken
version, so Python considers the cache current and keeps loading the broken code.

It presented as **three failing tests**, one of them a pre-existing golden-hash
test, with `grep` showing the source fully restored. `_PROGRAM_HW_DEFAULTS[0x65]`
read `14` in the file and loaded as `0`.

**Use `cp` to restore, not `mv`** — `cp` writes a new mtime. Or clear
`__pycache__` after any restore. The other revert-checks that day used `cp` in
both directions and were unaffected.

**The general shape:** a verification procedure has its own failure modes, and
this one reported *the code is broken* when the code was fine and the procedure
was broken. Same family as a control that cannot fail — except here the control
failed for a reason outside the thing under test, which is more convincing and
just as wrong.

### Why §105's ladder cannot be a reference

It is the measurement that started this enquiry and the one number in it that
cannot be pinned down: **its material is unnamed** (`method: "one preset with
steady material"`, preset not identified) **and its smoothing width is
unstated**. Two unknown parameters cannot serve as a reference for a measurement
that states both. A measurement written as a standalone result became a reference
three weeks later, and the fields that make a result reproducible are not the
fields that make it quotable.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
