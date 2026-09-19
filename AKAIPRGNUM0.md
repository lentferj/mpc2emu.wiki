# §AKAIPRGNUM0 — fallback-numbering-starts-at-1 proposed and REVERTED same night: it fixes an operating-procedure question, not our output (2026-08-31)


**Found sideways, not by looking for it.** s3ked was verifying the AKAI was
undamaged after a MIDI-flood power cycle (k2kremote's, unrelated to this
writer) and, while comparing a cold-boot state against their own
`clear_memory` baseline, noticed the two disagree: a cold boot leaves the
machine with `TEST PROGRAM` at PRGNUM 0 **and four ROM samples resident**
(`SINE`, `SQUARE`, `SAWTOOTH`, `PULSE`), while their own loader always runs
`clear_memory` first, which deletes samples before programs -- so every
measurement taken all night had `TEST PROGRAM` silent by construction, and
an earlier claim that a PRGNUM-0 clash there was "harmless" was correct for
the wrong reason (parked at a different number during capture, AND
believed-silent when the second half of that belief was actually an
artifact of the test workflow, not a property of the machine).

**Why it matters here.** `write_akai_bank` (`writers/akai_s3000_writer.py`,
the `_pnum` line inside `build_akai_volume`) numbers programs positionally
starting at 0 whenever the source gives no distinct, in-range numbering to
respect -- which includes every volume this project's OWN AKAI reader
produces, since it always reports `program_number=0` (a documented, correct
choice: 0 for every preset is "no information", and the fallback exists
exactly for that case). That put our own first-written program on PRGNUM 0
-- the same slot the machine boots into with an actually-sounding
`TEST PROGRAM`/`SINE` pair. AKAI volume loads APPEND rather than replace
(§94), so "power on, load a volume, play it" without a clear-memory first
is an ordinary sequence, not a contrived one -- meaning a real user, on real
hardware, with no unusual steps, could get an audible sine tone bleeding
under program 1 of a volume this project wrote.

**The fix that was built, then reverted.** The positional fallback was
changed to start at 1 (`n_written + 1` instead of bare `n_written`),
leaving source-honoured numbering (`_usable == True`) untouched. Two
pre-existing tests pinning the old 0-based numbers were updated, a new
roundtrip test was added, all confirmed to fail with the change reverted --
the usual bar for shipping it.

**Reverted the same night, Jan: this is not a converter defect.** Loading
with CLR first is the ordinary panel workflow, not a special precaution --
Jan does it as a matter of course, and it already clears the boot-resident
`TEST PROGRAM`/`SINE` before anything of ours loads. So the specific
sequence this fix was defending against ("power on, load a volume, play it,
no clear in between") is not how the machine gets used in practice; framing
it as "an entirely normal sequence, not an edge case" upstream in this same
note was the mistake -- an assumption about operating procedure, stated as
if it were a fact about the machine, and not checked against how the rig is
actually run before code changed to defend against it. Whatever hazard a
skipped CLR creates (and AKAI loads already APPENDING rather than replacing,
§94, means a skipped CLR has other consequences too, not just this one) is
a workflow question for whoever operates the machine -- s3ked's rig, in
this case -- not something this project's PRGNUM choice can fix from the
writer side. **All three changes (writer, both test files) reverted; the
positional fallback is back to starting at 0.**

**What's still true and worth keeping.** s3ked's underlying finding stands
independent of the fix that was built on top of it: a cold boot and a
`clear_memory`'d state are NOT the same S3000XL state (cold boot carries
`TEST PROGRAM` + four ROM samples resident; `clear_memory` deletes samples
first, leaving programs but no samples to sound), and an earlier claim that
a PRGNUM-0 clash was "harmless" during tonight's measurements was correct
for the wrong reason -- believed-silent was actually an artifact of always
running `clear_memory` before capture, not a property of the machine in
general. That distinction is real and worth remembering the next time
someone reasons about what state the AKAI is in; it just doesn't call for
a change on this project's side.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
