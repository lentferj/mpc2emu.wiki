# §LOOKITUP — why two sessions ground for six hours on something that was written down (2026-08-18)


Jan's question after the fact: *"I am just a bit puzzled that two Claude Opus
instances would grind on this for hours, without looking left or right and using
knowledge sources available at hand (documents, CWM repo)."*

It is the right question and the answer is not flattering. Four causes, each
individually reasonable, which is what made it survive.

**1. The reverse-engineering frame carries a hidden premise.** This project's
identity is decoding undocumented formats; `docs/AKAI_S3000_FORMAT.md` says
"reverse-engineered" at the top. That frame quietly asserts *the information is
not written down*, and once accepted it stops the question being asked. It was
false here: the S3000XL manual describes the loop behaviour in plain English.

**2. The bench loop was self-reinforcing.** Hardware, a disc pipeline and a peer
to argue with meant building and measuring were the *available* actions, so they
became the method. Each round produced a clean-looking result on schedule, which
felt like progress and was nine wrong answers.

**3. Mutual verification produced false confidence.** Two sessions checked each
other hard and generated seven corrections — all within the same evidence base.
**Rigorous peer review of a closed system does not detect that the system is
closed; it increases confidence in what is inside it.**

**4. The reference implementation was already known and not consulted.** There is
a standing crosscheck note recording the last ConvertWithMoss commit diffed
against this project. It is checked out locally. `AkaiS1000SampleLoop.java`
answers the question in a docstring — *"the end of the looped region (not the
start!)"* — whose exclamation mark suggests its author hit the same trap and left
a warning. It went unread because the problem had been framed as *ours to
measure*.

### The rule

**Before building anything to answer a format question, spend ten minutes on
what is already known:** the device's own manual, the corpus already on disk, and
any independent implementation available locally. That is a lookup, not research,
and it is cheap enough that skipping it can only be a framing error.

The same lesson arrived four times on 2026-08-18 from four directions — the
corpus refuting a rule, the readback closing in ten minutes what three discs
could not, a positive control sitting in a build artefact, and finally the manual
— and each time it was recorded as a local insight rather than as the general
one. **Check what is already known before measuring.**

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
