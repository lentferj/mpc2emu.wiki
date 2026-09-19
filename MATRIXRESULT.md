# §MATRIXRESULT — the conversion matrix ran, and all three findings were the instrument (2026-08-23)


Six of the eight routes measured on hardware overnight: 56 conversions, each
source bank played on its own machine and its conversions on the others,
everything through **one harness** — same JACK client, same note list, same
analysis — so a cross-machine comparison would not inherit three measurement
paths. Harness and 103 captures live in `~/temp/matrix/`, outside both repos.

### The result, stated as a positive rather than as an absence

    route                 tuning (conversion - source)
    E4B   -> K2000                +0.1 ct
    E4B   -> S3000XL              -0.3 ct
    KRZ   -> E4XT                 +1.1 ct
    KRZ   -> S3000XL              +1.4 ct
    S1000 -> E4XT                 -0.6 ct
    S3000 -> E4XT                 +0.8 ct

**All six routes are tuning-accurate to within 1.4 cents.** The E4B source
material is itself about **60 cents sharp**, and the AKAI writer reproduces
that detuning to within **0.3 cents** — fidelity, not error. Across all 56
conversions there were no silent patches, no octave errors and no dropped
notes.

Recorded in those words deliberately: "no defects found" reads a month later
as "we did not look hard", and this was a measurement, not a shrug.

### Three defects were raised and all three were withdrawn

**1. The analysis window was offset, by a different amount per machine.**
Note onsets were reconstructed from timing constants, and the reconstruction
omitted `record_program`'s 0.45 s program-change settle plus the K2000's extra
0.15 s bank-select wait. Every window was 0.45 s early, and the K2000's 0.60 s
— **a different offset per machine, in a comparison whose entire subject is
cross-machine agreement**. Confirmed against the audio: notes begin at 1.29 s
on the E4XT and S3000XL, 1.45 s on the K2000, exactly as the corrected
arithmetic predicts.

Correcting it collapsed an apparent "+9.5 cents sharp on the KRZ row" to
**+0.1**. The mechanism is worth keeping: those conversions now carry 100 cents
of vibrato because of [§KRZLFOPITCH](KRZLFOPITCH), shipped the same evening, so sampling
0.15 s later than the source read a different **LFO phase**. A fix made hours
earlier is what rendered the measurement bug legible as a tuning defect.

**2. Attack as 10→90% of smoothed peak measures transients, not attack.**
One onset frame grazing the peak makes a slow organ swell read as instant. A
transient-robust redefinition flipped the row median from **−0.77 to +3.27
octaves**. Two defensible definitions, opposite signs: the scalar does not
describe this material and neither number means anything.

**3. Spectral centroid is dominated by the noise floor.** It read −0.98
octaves where 85% rolloff read **0.00** on the same captures, because centroid
follows high-frequency tails and therefore each machine's floor.

### The gap underneath all three had no name

**Nothing measured how much a metric moves when nothing changes.** There was no
repeatability baseline, so there was no threshold below which an offset is not
a finding. Capture the same program twice per machine and compute the spread
before comparing anything; all three of the above would have been caught before
they were written down.

That is the same failure s3ked hit with an absolute pre-roll threshold and the
one this project has now met from several directions: **a property of the
instrument entering the measurement as if it were a property of the thing
measured.**

### Before this harness is trusted again

Onsets detected from the recorded audio rather than reconstructed; an
envelope-shape comparison instead of an attack scalar; rolloff instead of
centroid; and the repeatability pass. All four can be validated against the
103 captures already on disk before any new material is recorded.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
