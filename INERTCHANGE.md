# §INERTCHANGE — four defects in one night, all of them changes that looked applied (2026-08-24)


Not a bug report. A shape, recorded because four separate faults found in one
evening turned out to be the same one, and because none of them was detectable
without going to the machine and measuring.

**The four:**

1. **Loop-in-release** ([§E4BLOOPREL](E4BLOOPREL)) — the bit was set in the file. The machine
   did not honour it, so no looped sample we had ever written had a release.
2. **Sample binding** ([§E4BNAMEDEDUP](E4BNAMEDEDUP)) — the bank on disc was correct. On merge
   the machine bound five of six voices to a different bank's samples. It cost
   a listening verdict before anyone acted on it.
3. **The rate anchor** ([§E4BRATEANCHOR](E4BRATEANCHOR)) — wrong by 13-19% for months, sitting
   behind a 5% residual that the constant's own comment recorded as
   *"unexplained and not worth chasing"*.
4. **Preset placement** — `program_number` set, generator printed the numbers
   asked for, and the preset bodies carry the enumerate ordinal instead. The
   change was inert exactly where it mattered.

**What they share is not a subsystem. It is that everything upstream reported
success.** The file was right. The parameters read back right. The tests passed
— all 499 of them, at every stage, on every one of these. A test written in the
same style as our existing ones could not have caught a single one, because
each fault lives in the gap between what we wrote and what the machine did with
it, and our tests only ever compare us to ourselves.

**"Go to the hardware" is necessary and not sufficient, and defect 2 is the
proof (eosed).** That one WAS taken to the machine — Jan sat in front of the
E4XT and listened. He still could not see it, because what reached his ears was
another bank's audio wearing the right envelopes, and **nothing about that
sounds like a binding problem.** It sounds like a converter that got the release
wrong, which is precisely what he reported and precisely what we chased.

So the rule is not "measure on hardware". It is **measure a quantity the defect
can actually move.** His ears were a perfectly good instrument pointed at the
wrong quantity: no amount of listening distinguishes our sample from an
identically-named one, and the voice-to-sample map — which settles it in one
read — is not a thing anybody listens to.

### A guard anchored to a value has the lifetime of that value

Same evening, one level down from the anchor rule below, and from the bench
rather than the code.

A script driving the K2000's editor gained a sanity check after an earlier run
mis-navigated and corrupted a program. The check compared the field it had
landed on against **67** — the value that field happened to hold at the time it
was written. On the next run it fired on a field that was correctly navigated
and correctly valued, because 67 was no longer the number.

**Fixed by checking the TYPE instead**: does the value carry a literal `s`
suffix, i.e. am I on a seconds field at all. That is the invariant. A guard
anchored to a value stops guarding the moment the value legitimately changes;
a guard anchored to a type does not.

### And the asymmetry that makes guards worth having anyway

**The guard fired WRONGLY and the run still went well.** Clean abort, no hang,
no corruption, five minutes lost. The run before it had no guard: a nine-minute
hang and a program driven into a corrupt state that had to be restored field by
field.

**A false positive from a guard costs a re-run. A false negative costs the data
and the subject.** Worth erring toward guards that occasionally cry wolf.

### The index of open work is the thing that goes stale

s3ked, 2026-08-25, and it cost them two bench sweeps over ground already
covered.

A measurement sat recorded in their constants module since 2026-08-17 — the
positive half of a field swept to the top of its range, no saturation anywhere.
**Their notes' status line for that item still read "open, one measurement
away."** They read the status, believed it, and measured it twice more.

**Nothing was wrong anywhere. The fact was right in the file that holds facts;
the file that decides what to do next was stale.** And the consequence reached
us: two confident messages carrying a bound that was too narrow, and a clamp
here set to +40 when the field had been shown good to 99.

**The hazard applies directly to this project**, whose `TODO.md` and whose
constants can disagree about whether something is settled — and `TODO.md` is
exactly the file consulted to decide what to work on. **A stale "open" costs
repeated work; a stale "fixed" costs a defect nobody looks for.**

### A test that checks a MESSAGE rather than an EFFECT

Same review. An editor's `_nudge` carried an escape hatch: a value already
outside its range could be stepped back *towards* it, so it would not be
trapped. The step then went through an encoder that refuses anything outside
the range, so stepping down from 60 produced 59 and was refused exactly as 60
had been. **The hatch existed for two months and never once fired.**

**The test asserted only that the refusal WORDING was absent** — and on the
error path it is. It never asserted the value moved. **A test that checks a
message rather than an effect passes on the failure it was written to
prevent.**

Audited ours the same day: no test here asserts the absence of a message in
place of an effect. Worth re-checking whenever one is added.

### An anchor must be an identifier, not prose

s3ked's, 2026-08-24, and it generalises the docstring rule above rather than
repeating it.

A scripted edit to their parameter table was anchored on the note text
`range as written: "0 to 12 semitones"`. **Two unrelated parameters carry that
string byte for byte** -- the filter key-follow they had measured, and a
pitch-bend depth. The replacement took the first, so for several hours a
pitch-bend field was documented as a hardware-measured filter parameter and the
measured field carried no note at all. **Nothing looked wrong. Every test
passed. No test asserts that a note describes its own field, and it is not
obvious how one would cheaply.**

The two coincidences are both ordinary: two fields sharing a documented range,
and a house style that renders every range identically. **The more consistently
a table documents its units, the more of its rows look alike to a search.**

**Audited our own edits against this the same evening**, since this project's
docs and tables are the same shape and every edit tonight was a scripted
string replacement. One instance found: the KRZ key-track read carried the OLD
comment ("the conversion goes through `key_track_to_filter_amount`") six lines
above the NEW one, because the code beneath it was replaced and the comment
above it was not. Benign -- it described a conversion that had just been
removed -- and it is exactly how a comment starts lying.

**The rule: anchor on a name and an offset, never on prose.** And when a
scripted edit replaces code, check what is directly above it.

### A docstring that specifies behaviour is a test that has not been written

s3ked's line, and the sharpest summary of the week from either project. **Three
times the correct statement was already written down and the code did something
else:**

- `_akai_tune_units`' own comment said *"the factor is 2.56, NOT 16"* while the
  reader divided by 16.
- §67's closing sentence — *"every stage of both envelopes is a rate"* — was
  true, measured for one stage, and doing load-bearing work for another that
  had never been tested.
- `_akai_sustain_fraction`'s docstring said it returns *"the midpoint of the
  band"*; it returned the band's lower edge, and re-rounding pushed five of
  eight probed values down a byte.

A fourth, found the same evening: `_ak_rate_seconds` carries a long note
explaining why it must extrapolate rather than clamp, and **its own inverse
thirty lines away was still clamping** — mapping half the corpus onto two
numbers, and turning a 10 ms mute cut into 210 ms.

None of these needed new knowledge. Each needed the docstring to be executable.

### The rule that generalises

**A label is the least trustworthy thing in a file, because it is the one part
nothing verifies.** That was said about preset names and it reaches further:

- a preset **number** is a label — defect 4 is exactly that
- a bank's stated preset **count** is a label
- a **name** is a label, and [§E4BNAMEDEDUP](E4BNAMEDEDUP) is what happens when the machine
  uses one as an identity

**Anything the machine does not have to act on can drift without anything
upstream noticing.** So identify things by a field the machine demonstrably
acts on — a root key it transposes by, a byte it slews at — and treat every
label as a hint to be confirmed.

### And the corollary for the bench

Three analysis errors the same night ([§E4BRATEANCHOR](E4BRATEANCHOR)'s withdrawn 78-79, the
withdrawn loop null, the withdrawn decay "contradiction") share a *different*
single shape: **a method whose limits were never checked against the size of the
thing being measured.** A 5 ms window against a 3 ms loop. A fit window standing
in the noise floor. A constant under active suspicion used as the fixed point of
a comparison.

All three produced results that looked *fine* — a clean null, a plausible bias,
a confident prediction. **None of them looked like an error from the inside.**
Two of the three were caught only because someone asked for something specific:
residuals by thirds rather than an R2, and the true loop lengths out of the
file. **A summary would have given nothing to ask about**, which is the
practical argument for reporting raw shapes between sessions rather than
conclusions.

**The one rule that would have caught all three before they were sent
(eosed):** a result that looks fine from the inside is no evidence the method
could have seen the alternative. **Ask what the measurement would have shown if
the opposite were true, and check the instrument can show it** — before
reporting either an effect or its absence.

Applied to the three: a 5 ms window asked "what would a 3 ms period look like
here?" answers *nothing*, so the null was uninformative before it was wrong. A
fit reaching into the noise floor asked "what would a straight line look like
down there?" answers *bent*, so the bias was an artefact before it was
measured. And a prediction from a constant under active suspicion asked "what
would agreement look like?" answers *nothing I could distinguish from my own
error*.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
