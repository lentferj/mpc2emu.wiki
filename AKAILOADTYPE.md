# §AKAILOADTYPE — LOAD type 1 loads no samples, contradicting our SAVE-type note (2026-08-18, OPEN)


s3ked measured on the S3000XL: `trigger_load(1)`, documented as ALL PROGS+SAMPLES,
loaded six programs and **zero** samples — free memory unchanged, capture silent
at −70.3 dBFS. `trigger_load(3)` then loaded all six samples. Reproduced on the
machine's own `BOOT SYSTEM#` volume, so it is not a property of our disc.

This contradicts the TODO row on [§AKAIAUX](AKAIAUX), which has **type 1 writing programs and
samples**. That reading came from SAVE behaviour. Two possibilities, and nothing
yet distinguishes them:

1. LOAD and SAVE type numbers are **separate namespaces** that happen to overlap,
   in which case our note is right about SAVE and says nothing about LOAD.
2. One of the two readings is simply wrong.

**Deliberately recorded as a contradiction rather than folded into the existing
note.** s3ked's evidence is a direct measurement, repeated, on two volumes; ours
is an inference from the save page. Overwriting one with the other would destroy
the disagreement, which is the only thing currently pointing at the answer.

**Cheap next step, no hardware:** a real library disc saved as ENTIRE by the
machine tells us what a type-0 volume contains; comparing the LOAD menu's own
labels against the SAVE menu's, on the panel, settles whether the numbering is
shared. Until then, use LOAD type 3 for samples.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
