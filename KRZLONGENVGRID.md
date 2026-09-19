# §KRZLONGENVGRID — `KRZ_ENV_TIME_GRID`'s 5-10s band is unconfirmed at these durations (2026-08-27)


Filed while confirming [§KRZRELKNEE](KRZRELKNEE). Not yet resolved -- this is the
open-question half, for whoever picks it up next.

### What's measured

The 7s-hold capture of `SPACE_ISO2.KRZ` (encoded Dec1 5.1s -> 3%, Rel1
6.5s -> 0%, both in `KRZ_ENV_TIME_GRID`'s `(5, 10, 0.10)` band) shows, from a
settled sustain:

    t after note-off   dB rel. note-off level
    0.0 s               -0.4
    0.2 s               -14.6
    0.5 - 6.5 s          -14 .. -18   (roughly flat)
    8.0 s                -20.4

Two phases: a fast ~14 dB drop in the first 0.2s, then an unusually SHALLOW
tail -- about 0.8 dB/s, nowhere near the intended ~15.3 dB/s, and nothing
close to reaching silence by 8s.

### Two live hypotheses, not distinguished yet

1. **The grid segment itself is wrong.** `KRZ_ENV_TIME_GRID`'s bands were
  laid out with the byte OFFSET LAYOUT confirmation (2026-06-24) but the
  [§CORPUSRT](CORPUSRT) rate-law campaign that validated the K2000-is-a-rate-machine
  conclusion only ever measured Rel1 at **1.00s and 3.00s** -- both inside
  the finer 0-2s/2-5s bands. The 5-10s segment (0.10 s/byte step) has no
  independent hardware point behind it.
2. **Note-off timing relative to a long DECAY stage.** [§CORPUSRT](CORPUSRT)'s own test
  subject (program 199's edit buffer) was deliberately built to jump
  straight to sustain -- "no filter stage, envelope jumping straight to
  sustain so the release is the only thing moving" -- specifically to avoid
  whatever this interaction might be. This project has never measured a
  release starting after a multi-second DECAY stage before.

### What would settle it

A bench sweep of DEC1/REL1 TIME bytes confined to the 5-10s band, on a
subject with an instant decay (same shape as [§CORPUSRT](CORPUSRT)'s qualified subject,
so a note-off at any hold length starts release from the same settled
level) -- extending the rate-law method past 5s for the first time. Until
then, do not trust a KRZ-written decay or release longer than ~5s to land
where its seconds say it should.

Related: [§KRZRELKNEE](KRZRELKNEE) (found this), [§CORPUSRT](CORPUSRT) (the rate law this borders).

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
