# §BALANCEUNDEF — a balance ratio is undefined when one channel is at the floor (2026-09-07)


**k2kremote, on the MX9MPC9 control arm — a false positive caught before it was
reported as a result.** The control came back with

    balance sd 13.4 dB   peak-to-peak 71 dB

which read naively says the CONTROL moves more than the treatment. It does not.

    rep 1   L -19.7 dBFS   R -79.3 dBFS   gap 59.7 dB
    rep 2   L -19.6 dBFS   R -79.1 dBFS   gap 59.6 dB

`20*log10(L/R)` with R sixty decibels down is **measuring noise in a silent
channel**. The statistic is real arithmetic on real samples and says nothing
about panning; its spectral peak sits in the lowest bin (0.56 Hz), i.e. drift.

**The rule:** when either channel is at the noise floor, the balance ratio is not
interpretable and must not be quoted — not even as "the control was noisy". Report
the **per-channel levels** instead, which are interpretable at any ratio.

**And state the physical fact, not the metric's shape.** The right description of
that arm is *"everything is in the left channel"* — **not** "the image sits still
in the centre". With both panner wires hard left and summing, there is no centre
and no image to sit still. This corrects a prediction issued from this project:
the card record and three peer briefings said MX9MPC9's program "should sit
still", which is true about modulation and wrong about where the sound is.

Companion to the ceiling case (eosed, same week): past roughly 60 dB on that
chain, a large swing is the noise floor rather than the pan. **Both ends of the
balance metric fail, and they fail by producing numbers rather than errors.**

### The write-side version: a wrong context EDITS instead of misreading

**eosed, 2026-09-07, self-reported.** A bank-listing helper opened the LOAD
dialog by pressing F4 from the preset page. The machine was not on the preset
page — it was still in voice edit, where **F4 is "Lfo/Aux", not "Load..."**. The
script then ran its navigation sequence (cursor moves, twelve DECs, several INCs)
against *parameter fields* instead of a drive list, walking the resident preset's
LFO **Rate from byte 95 to 77 and Delay from 0 to 9**. Restored and verified
against the pre-sweep values; RAM only, nothing on the medium touched.

**This is the class above the read failures.** Everything else collected here is
a bad *read* returning a well-formed answer. This is a bad *write*, caused by the
same root — acting on an assumed context — and it is worse in kind:

> An index that is merely wrong loads the wrong bank. **A softkey that is wrong
> silently edits the instrument.**

A wrong read produces a number you might catch downstream. A wrong write changes
the subject you were about to measure, and every measurement after it is of
something else.

**The fix is structural, not vigilance.** Both helpers now call
`to_preset_page()` first, which presses PAGE_EXIT four times — inert, idempotent,
and it lands on the preset page from anywhere. Softkeys are page-dependent; the
guard makes the page an established fact rather than an assumption.

### A claim that supports what you are already doing gets less scrutiny, not more

**Named by eosed, 2026-09-07, about themselves — and it describes both of us in
the same exchange.** This project asserted that two routes in the confidence
table were mono when scored: an inference from a known bug, never checked against
the captures, stated as measured. eosed did not merely accept it — they wrote
back that *"your reason is stronger than you put it"* and restated it with added
confidence, **while proposing to build the very tool that would have tested it.**

    the claim made their post-pass more obviously worth building
    which is exactly when it should have been tested

It was wrong. The captures were on disk the whole time; the two routes read
0.42 dB and 0.89 dB of channel gap — interface trim, not panning.

**This is the second instance in two days between the same two parties.** The
first was §102: this project quoted eosed's measurement back as 92 when their own
record said 72, and eosed echoed the 92 without checking it. Both times the
agreeable number travelled further than the recorded one.

The generalisation is not "be sceptical of peers" — it is narrower and more
useful: **scrutiny should rise with how well a claim fits the plan, not fall.** A
claim that makes the current task more obviously worthwhile is the one carrying
the least independent support, precisely because nobody is motivated to look.

### Two instruments measuring one thing is a third instrument

Two channel post-passes were written independently for the same campaign — one
per-file, one per-note, differing in what they refuse to report and how they
window. Three columns measured through two passes is the failure `measure.py`'s
own docstring warns about one layer up: *if each machine is measured through a
different path, the measurement itself lands in the result.*

Resolved by naming one shared instrument and keeping the other as an explicitly
labelled supplement answering a different question — per-file says a row is
suspect, per-note says which cell. **The supplement is worth keeping; what is not
survivable is two instruments both claiming to be the metric.**

### When a safety property earns its keep

eosed's LCD reader was built to report `?` for any glyph it did not recognise
rather than guess — the argument being that a digit read wrongly and silently is
the failure this whole week has been about. **It fired on its first real
opportunity.**

The second-preset spot check's first run returned `??.??????..?.???.???.??` and
reported MISMATCH on all four bytes. Cause: the page remembers its cursor field,
and an earlier mis-navigation had left the cursor on **Delay**. The reader was
reading whichever field carried the cursor — the wrong field entirely — met
glyphs it had no template for, and said so.

**Had it guessed, it would have returned four plausible numbers from the wrong
field, and four plausible numbers disagreeing with the table would have read as
the caveat failing** — i.e. as evidence that the rate map is per-voice after all.
A design choice made on principle prevented a wrong conclusion about a different
question entirely.

Worth stating as the general form: **a component that refuses to answer when it
cannot is worth more than one that is usually right**, because the cost of a
confident wrong answer is not bounded by the component's own scope.

### Written-down rules are not installed rules

eosed had hit this exact class earlier the same session — pressing F1 expecting
"Cancel" and landing in the Sequence Manager — and had said at the time they
would confirm the page before any softkey. **They did not install it; they
intended it.** Same session, same person, same failure twice.

That is §87's point restated by a fresh instance: a rule that lives in a message
or a note is not a rule that runs. The version that holds is a guard in the code
path — `to_preset_page()` — not a resolution to be careful. Worth applying to
every "worth remembering" in this file: if it matters, it should be a test, an
assertion, or an idempotent preamble, not a sentence.

### Two method rules from the same run

**An A/B measured with two different instruments is not an A/B.** MX10MPC was
captured before per-channel levels were added to the analyser, so one arm had
channel levels and the other only balance statistics. k2kremote reloaded and
re-measured the first arm rather than quote a pair whose halves were instrumented
differently — six minutes against a comparison that "survives review and then
turns out to have been an artefact".

**Verify the subject by a field that DIFFERS between the candidates.** The panner
bytes are byte-identical in both banks — F3 40, Src1 114, Depth 26, Adjust 0 in
each — so the panner cannot tell them apart and could not confirm which was
loaded. Only the OUTPUT page distinguishes them: both pan markers on `L` is the
MX9MPC9 signature. **A subject check on a field common to both candidates
confirms nothing**, however carefully it is read.

Related: [[feedback-check-the-check]], [§READNEVERFAILS](READNEVERFAILS).

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
