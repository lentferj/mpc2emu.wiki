# §ASKFORDEFINITIONS — the two corrections that came from questions, not measurements (2026-08-18)


Seven claims were corrected on 2026-08-18. Five fell to measurements. **Two fell
to someone asking what a phrase meant**, and both were later and cheaper than
they needed to be.

```
"a caveat in a docstring does not defend against a printed number"   measurement
"the block codes are slot-relative"                                  measurement
"the loop plays 11% fast"                                            measurement
"the duplicate name caused the crossing"                             measurement
"the sample-data address is the cause"                               measurement
"a looped program plays the sample before the one it names"          QUESTION
"positional, not ordinal"                                            QUESTION
```

The last one is the clearest case. Nothing about *"positional, not ordinal"*
looked shaky: it had a confirmed hardware measurement under it, it had survived
review by both projects, and it was written into four files across two
repositories. Jan asked **what "a looped sample at the pool base" meant** — not
whether it was true — and the phrase did not survive being made precise. Stating
it exactly revealed that both properties had moved together in every test, and
that the machine's own address assignment makes them inseparable by construction.

**Why a request for a definition is a sharper instrument than a request for
evidence, and why it gets asked less:**

* It costs the asker nothing. They need no competing hypothesis, no data, and no
  standing in the argument — only the observation that they cannot restate the
  claim in their own words.
* **It cannot be deflected by pointing at the data**, which is the usual escape
  for a claim whose evidence is real but whose wording overreaches. Both of these
  claims had genuine measurements behind them; the measurements simply did not
  support the sentence that had been built on top.
* It is uncomfortable to ask between people who both know the material, because
  it can read as not having followed. That is precisely why neither project
  asked it of the other all day: **both asked for evidence, and evidence was
  always available.**

s3ked's summary, which belongs here in their words: *"a confound dressed as a
control"* — the test built to discriminate the two properties moved both together
and discriminated neither.

**The practice to adopt:** before a finding is written into a notes file, restate
it in one sentence without reusing any of its own terms. A claim that cannot
survive that has a definition problem, and no amount of confirming data will
surface it.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
