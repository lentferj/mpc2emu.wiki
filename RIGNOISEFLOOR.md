# §RIGNOISEFLOOR — the measured run-to-run floor, and what sits above it (2026-09-07)


Every confidence number produced before today assumed run-to-run variance was
small without a single measurement supporting it. Four routes re-run hours apart,
across bank reloads and a RAM clear each time, on two rigs:

    route   n     mean |d|   p95     max     what is above the floor
    E4     40     0.033 dB*  0.04*   0.26*   * excluding the affected note
    MPC    43     0.095      0.47    1.43    one note, bleed the longer gap removed
    S3     24     0.254      1.50    2.04    five of six known-unstable patches
    S1     24     0.049      0.05    0.84    one note

The second rig gave 44 cells at mean -0.002 dB, **sd 0.010**, max 0.05.

**Use 0.05 dB as the floor and 0.3 dB as the threshold.** Roughly 50 note-pairs
sit at or under 0.05 dB, and **nothing benign in 131 note-pairs exceeded 0.3 dB**
— everything above it had an identified cause. Any spread in the confidence table
is therefore two orders of magnitude above the noise: the sds are signal.

**The floor also bounds which explanations are available**, which is worth more
than the quality figure. At hundredths of a dB a large discrepancy cannot be a
flaky capture, so it must be a real property of the setup or a wrong subject. That
reasoning resolved this day's largest false alarm faster than the direct check
did, and it is the argument for measuring a noise floor early rather than as a
final polish.

**An old finding reproduced by an unrelated method.** §55 recorded a repeatability
check in which five of six patches of one source family were unstable and one was
clean. Today's diff, with nothing about its method chosen to look for that:

    the clean one   max |d| 0.024 dB     <- clean again
    the other five          0.076 .. 2.039

Same five, same odd one out, months apart, different instrument and different
question. **A confirmation nobody was aiming at is stronger than the original
measurement.** It also means that route's spread partly reflects unstable source
material rather than conversion inconsistency — bounded at about 2 dB, so it does
not account for a 4-6 dB sd, but it is not zero either.

**And it is NOT the [§NOTESWAP](NOTESWAP) defect.** That route's largest differences spread
across notes rather than concentrating on the last one, and it shows no one-slot
spectral pairing. The positional offset is specific to one route, not a property
of the last note or of the rig.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
