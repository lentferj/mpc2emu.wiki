# §READNEVERFAILS — four interfaces in one night where a bad read returns a well-formed answer (2026-09-06)


Four independent interfaces, three machines, one evening. **None of them errors.
All of them return something shaped like an answer.** Collected because the
individual findings are each filed elsewhere and the pattern is worth more than
any of them.

| interface | bad read returns | filed |
|---|---|---|
| AKAI partition table past the last real partition | 19 "volumes" with non-printable names | TODO, partition-G |
| E4XT voice index past a preset's real voice count | plausible key ranges and cord contents | [§PANMOD](PANMOD) / eosed |
| K2000 refused DSP function code | **another legal function of that block** | [§K2ALGWALK](K2ALGWALK) / k2kremote |
| our own parsers, for a field they never populate | `0.0` | [§K2PANWIRES](K2PANWIRES), E4B AmpPan reader gap |

### They are not all the same species (k2kremote's distinction)

The first two, and our own unpopulated fields, return data that is **well-formed
and wrong**. The K2000's refused code returns data that is well-formed, wrong,
**and causally connected to what was asked** — the device really did respond to
the input, just not with what was requested.

**That third kind is the dangerous one**, because the standard defence against a
bad read is to check that the thing you poked responded at all — and here it
did. Liveness is not correctness. The only defence that worked was reading the
value back from an independent place (the stored byte) rather than trusting the
render.

### What actually caught each one

Not scepticism — a **second, independent** route to the same fact:

- the partition garbage: **validating name bytes** (printable ASCII in a fixed
  12-char field), not comparing listings
- the voice-count echo: noticing two presets returned **identical** contents for
  voices 1-7, and declining to give a count at all
- the refused code: **pairing the typed code against the stored byte**, so a
  refusal is visible as a repeated byte rather than as a plausible name
- our unpopulated fields: checking the parser **mentions the field** before
  believing a zero. Three separate nulls this evening measured nothing rather
  than measuring zero (KRZ algorithm attr, E4B `lfo1_to_pan` twice)

### The rule — two forms, and the weak one is not enough

The first form written here was:

> A null is not evidence until the detector has been shown able to produce a
> non-null.

**That is the weak form, and k2kremote showed it does not cover their own case.**
The refused codes were never nulls: every one returned a real function name,
promptly, from a live device, different from the previous reading, and causally
downstream of the exact key pressed. A liveness check passes trivially — the
detector was emitting non-nulls all night, one per second, and every one was
wrong.

**The strong form, which swallows all five species (k2kremote's wording):**

> **A measurement is not evidence until the apparatus has been shown able to
> produce a reading that CONTRADICTS the one you got.**

Liveness is the weak version of that; **distinguishability** is the strong one.
Put practically: *ask what reading would have appeared if your hypothesis were
false, then check the apparatus can produce it. If it cannot, you have built an
instrument that only says yes.*

**Both are worth keeping.** The weak form is operationally cheaper and catches
the commonest case — a dead detector, which is four of the five rows above. The
strong form catches a live detector answering a different question, and on
tonight's evidence that is the one that actually cost hours: the June byte-40
mislabel, the fallback generalisation, and a panner correctly wired into two
wires that summed.

Seen in that light, the successful probes tonight were all contradiction tests,
not liveness tests:

- **`Pad` pushed UPWARD** ([§K2PANWIRES](K2PANWIRES)) did not merely show the level could move;
  it showed it could move in a way incompatible with "the block is out of
  circuit". Pressing it down against a floor of 0 was a liveness test and proved
  nothing.
- **The stored byte** read alongside the panel is a second channel that CAN
  disagree with the first — and did, on the very first block.
- **s3ked's absent fundamental**: the predicted 8.77 Hz sitting 40.7 dB below the
  observed peak ([§AKAILFO2RATE](AKAILFO2RATE)) is a reading the apparatus could have produced
  and did not.
- **eosed's negative control** at 0.28 dB against a positive at 77 dB.

**Provenance note, for accuracy.** The refusals were not caught by reasoning
about them: they surfaced because this project insisted on *measured pairs*
rather than reconciling a 60-versus-61 discrepancy by argument, and the byte
column then disagreed with the panel immediately. Had the inference been allowed,
the table would have shipped wrong and self-consistent.

Related: [[feedback-check-the-check]], [[feedback-symptom-not-diagnosis]].

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
