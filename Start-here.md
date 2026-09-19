# Start here

**mpc2emu** converts sampler libraries between formats — Akai MPC, AKAI
S1000/S3000, E-mu E4XT/EIII, Kurzweil K2000. The thing that makes it
unusual is not the formats. It is that the conversions are **measured
against real hardware** rather than transcribed from documentation,
because the documentation is often wrong and the machines disagree with
it in ways you can hear.

This wiki is the working log: what was measured, on what, and what it
cost to find out. **[The full index](Findings-index)** has all 302
sections. This page picks a few worth reading first.

---

## If you read one thing

### [KRZDECSPAN](KRZDECSPAN) — the decay, and why no constant factor could work

A note whose sustain is zero *is* its decay. Converted "correctly" by
the numbers, one such program came out at **55 % of the source's
length** by ear.

The obvious fix is a correction factor. Fitted against one program it
read 2.99, then 3.49, then 3.76, then 3.97 as measurements accumulated —
which looks like an estimate converging badly. It was not. **It was
tracking how much of each note's fall the *sample* was doing.**

The source machine's decay is convex; the target's is a straight line in
dB. Two different shapes can be matched at one depth only, and where
that depth lands in time depends on the sample. Proved on a pair of
programs built to differ in *nothing* but their sample: one needed
2.99×, the other 3.52×. A constant required those to be equal.

![The four machines on one decaying note](example3-decay.png)

https://github.com/user-attachments/assets/86101a14-5609-4419-a1e6-46217c161a93

Source, then three conversions, level-matched. Before the fix the third
trace was half the length of the others.

---

## For AKAI S1000 / S3000 people

- **[AKAIIMG](AKAIIMG)** — disk images written, read back, and found
  byte-identical to an independent implementation. The check that makes
  the rest of the AKAI work trustworthy.
- **[AKAIRELSPAN](AKAIRELSPAN)** — the release is the one envelope stage whose
  endpoint neither machine defines the same way, and it made converted
  releases run nearly twice as fast.
- **[AKAILOOPRATE](AKAILOOPRATE)** ⚠️ — *withdrawn.* "The loop plays 11 % fast"
  turned out to be a stacked sine in the measurement. Kept because the
  mistake is instructive.

## For E-mu people

- **[ENVSPAN](ENVSPAN)** — the EOS envelope byte is a **rate**, not a time.
  Settled on hardware after being assumed the other way for months.
- **[E4BRATEANCHOR](E4BRATEANCHOR)** — our rate law was 18–25 % fast, and four fresh
  measurements decided which anchor was wrong.

## For Kurzweil people

- **[KRZENVLOOP](KRZENVLOOP)** — an envelope held past its own total re-cycles
  instead of holding silent. Looked like a firmware quirk for four days;
  it was a byte-layout bug of ours writing into the loop flag.
- **[KRZLEVELCURVE](KRZLEVELCURVE)** — the envelope LEVEL field is dB-linear, not
  linear amplitude. A 3.26 % sustain measured −69 dB on hardware.

## On method — the ones that cost the most

- **[RULER](RULER)** — a ruler that saturates against its source is measuring
  the source.
- **[POWEROFF](POWEROFF)** — every symptom fitted a clever theory, and nobody
  enumerated the cheapest cause first.
- **[CORPUSRT](CORPUSRT)** — round-tripping the whole corpus, and the eight
  defects it found in two hours.
- **[MPC3XPM](MPC3XPM)** — the MPC's `.xpm` is gzipped JSON, not XML. Found by
  looking at the bytes after the parser had been written against the
  documented format.

---

## About the withdrawn entries

Some pages are marked **withdrawn**. They are kept on purpose. A
measurement that was wrong, believed, and acted on before it was caught
is usually more useful than one that was right first time — it shows the
check that was missing. Every one of them says what failed and how it
was found.

Sections are cited in the source by their `§CODE`: a comment referring
to `§KRZDECSPAN` is the page [KRZDECSPAN](KRZDECSPAN).
