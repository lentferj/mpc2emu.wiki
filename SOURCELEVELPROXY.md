# §SOURCELEVELPROXY — sample level does not stand in for a missing source column (2026-09-07)


A conversion measured ~8 dB below its bank peers, uniformly across all probe
notes — key-independent, so a static gain difference rather than a mapping or
keygroup effect. Its trim and its velocity→amplitude cord both matched
programs that were *not* quiet, so neither distinguished it, and the remaining
hypothesis was inherited source level.

**That hypothesis could not be tested, because the source column does not
exist.** The source instrument for that route has never been on the measurement
rig — no source role and no rig entry for it anywhere in the campaign's
metadata.

The available proxy — median RMS of the samples embedded in the built bank,
plus the voice trim — **is too weak to substitute**. Against measured output
peaks on two machines it gives r = +0.44 and +0.58 with residual sd 8–9 dB. RMS
is the wrong predictor for a peak measurement, and the envelope and filter sit
between them.

What the proxy *can* support is narrower and still worth having: the program in
question is **not among the largest residuals** on either machine, so it is not
anomalous relative to that bank's material — the peer-mean comparison had
assumed peers were comparable material, and three programs sharing its trim and
cutoff have samples running 2–14 dB hotter.

**The proxy contradicts a note we had been re-using as settled, and the
contradiction STANDS — but read the whole sequence below before citing it,
because it was retracted and then un-retracted within the hour.**

A program in the same bank is recorded as inherently quiet at source. Its
material is **+3.2 dB above the bank median inside the built bank and +4.6 dB
above it in the original source WAVs** — measured twice from independent
artifacts. Its output is the quietest in its route on **all three targets**.
Loud material, quiet everywhere. That is the contradiction and it is unresolved.

**THE SEQUENCE, because it is the more useful finding:**

1. The contradiction was reported and filed.
2. It was retracted: a re-run of "the same bank" gave a reading **38 dB**
   louder, so the original row looked like a bad capture. This note was edited
   to say the contradiction had evaporated.
3. The retraction was itself withdrawn. **The re-run had loaded a DIFFERENT
   BANK.** Bank index 2 was the intended bank on one disc build and a different
   bank on the next. Nothing was ever re-measured; two captures of two
   different programs differ by 38 dB because they are two different programs.

**So the "silently bad capture" never happened, and neither did the anomaly it
was invented to explain.** Both the alarming measurement and its reassuring
refutation were the same error wearing opposite signs.

**The operative rule, and it was stated by the session that then broke it, hours
earlier, in writing: BANK INDEX ORDER IS NOT STABLE ACROSS BUILDS. SELECT BY
NAME AND VERIFY THE CONFIRMATION.** A screenshot of the load confirmation was
deliberately taken and never read, because the reader already knew what it would
say. Knowing the rule is not the safeguard; performing the check is.

**A corollary that cost real time here:** a cross-bank comparison does not
announce itself as one. Machine parameters read from bank A were compared
against file values from bank B and disagreed in three places — which read as a
substantive finding about parameter/file divergence, and was simply two
different banks. **When a comparison disagrees in several independent ways at
once, check that both sides are the same object before explaining the
disagreement.**

**Rule.** When the missing measurement is a source column, a file-side proxy
bounds the question, it does not answer it. Say which one you did.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
