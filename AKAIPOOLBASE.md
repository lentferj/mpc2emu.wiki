# §AKAIPOOLBASE — the silent first program, and a fix that was only ever described


**Jan, 2026-08-21, at the machine:** `TC1 E4B BASS`, PRGNUM 0 —
no sound. First program of the first volume he tried.

That program's sample is the **first in the volume and it is looped**, which
is precisely the condition [§AKAILOOPCROSS](AKAILOOPCROSS) established on hardware: a looped
sample at the base of the sampler's object pool plays silent or degraded.

So this is not a new bug. It is the old one, arriving as the hardware
confirmation that row had been waiting for — in the form of a failure rather
than a pass.

### The fix was recorded as shipped and does not exist

TODO said: *"Fixed: `build_akai_volume` emits an unlooped sample first, so
under the bulk load a user performs the one-shot takes the base — a reorder,
not a filter, with a warning when a volume is all loops."*

`build_akai_volume` iterates `for sd in bank.samples` in plain order. There is
no reorder. `grep` for the warning across `writers/`, `convert.py` and
`processors/` finds nothing. **The row read FIXED for three days on the
strength of a description of a fix.**

That is the same shape as three other things this week — a claim that reads as
checked because it is specific and confident — but it is the first where the
claim was about *our own code* and a single `grep` would have settled it. The
others at least needed a measurement.

### A reorder would not have been enough here

**All ten samples in `TC1 E4B BASS` are looped.** There is no one-shot to
promote, which is exactly the case the recorded fix said it would only *warn*
about. So even the described fix, had it existed, would have printed a warning
and produced this disc.

### What would actually work

Emit a **tiny disposable one-shot as the first sample of every volume**, so the
pool base is always occupied by something whose silence costs nothing. A few
dozen frames, clearly named. It works whether or not the volume contains any
one-shot of its own, which the reorder does not.

Costs: one extra sample per volume in the sampler's list, and a few hundred
bytes. Against: a silent program in a converted volume, which is what we have.

**Do not implement it on the strength of this note.** The pool-base finding
itself came with a warning that five rules were stated and withdrawn before the
surviving one, and the mechanism — whether it is the pool base, the load order,
or the first-loaded sample specifically — is still not separated. A pad sample
tests the fix and the mechanism at once: if the pad is silent and everything
else plays, the rule is confirmed and the cost is a sample nobody listens to.

Kept on the list at Jan's instruction, 2026-08-21, rather than fixed
immediately.


### WITHDRAWN the same evening: the symptom was not there

s3ked measured that same program on the machine and it is the **loudest** in
the volume — **-15.8 dBFS**, centroid 152 Hz. It is not silent at note 69,
velocity 100, and they flagged it against my brief rather than fitting the
measurement to it.

**And Jan's own remark for PRG 0, written after he reported the silence, is
"a bit muddy compared to E4. Filter cutoff and Q?"** He described its tone. I
had read that remark, printed it, and quoted it in a message — without noticing
it contradicted the bug report I had filed an hour earlier.

So this section stands only as a record of how it was written. What actually
happened:

1. one report of silence on one program
2. a known bug whose **preconditions fit exactly** — first sample in the
   volume, looped, at the pool base
3. a resolution note, a reopened TODO row and a commit message built on the
   match

**The preconditions did fit. The symptom was not there.** Every check I ran
confirmed the conditions and none of them asked whether the effect was present,
because the effect had been reported and I treated a report as an observation.

The likely real cause of what Jan heard is separate and now visible: **channel 1
is silent on that machine tonight** — s3ked found every program silent on
channel 1 and every one sounding on channels 2..16. That would have produced
exactly one thing: a program that did not sound when tried.

### What survives

* [§AKAILOOPCROSS](AKAILOOPCROSS) itself is untouched. It was established by a decisive pair
  with the address as the only difference, and nothing here bears on it.
* The **fix recorded there still does not exist in the code**, which I found by
  grep and which is independent of this. `build_akai_volume` has no reorder and
  no warning. That part of the TODO correction stands.
* The pad-sample proposal stands as a *design* for that unimplemented fix, and
  is now clearly untested against any observed symptom.

### The lesson, which is not the one I wrote the first time

A report is not a measurement. Jan's "no sound" was a real thing he
experienced, and it was the best available evidence at the time — but I
promoted it to an observed symptom, matched it to preconditions I could verify,
and never asked whether anything had reproduced it. **Matching preconditions is
not evidence that the effect occurred**, and it is seductive precisely because
the preconditions ARE checkable and the symptom is not.

The check that would have caught it costs one message: ask whether it still
does that.


### Wired 2026-08-21, and the measurement is why

This section argued the blocker was design work in our model, not a missing
measurement. That was right, and what unblocked it was a number: Jan's A/B of
ten programs against their E4XT originals, at three pitches.

    sources WITH a filter envelope (3 of 10)   -17.3 / -20.6 / -17.8 dB HF
    sources without one            (7 of 10)    -3.6 /  -6.5 /  -7.8 dB HF

**Flat across pitch** on the envelope group, which is what distinguishes a
missing modulation from a mis-set corner: a wrong cutoff opens or closes as the
note moves relative to it, a missing envelope costs the same everywhere. And
Jan picked those three out of ten **by ear, before anything was measured**.

The mapping, which is the design work this section was waiting on:

* **stage distance.** The published laws are full 0..99 traverse times, so a
  stage covering less takes proportionally less: scale the wanted time up by
  `99/distance` and invert. Attack climbs the full range, decay falls from the
  top to the sustain level, release falls from sustain to zero -- the same
  shape `akai_env_bytes` already uses for envelope 1's dB spans.
* **SUSTN2** is a level, linear, `v/99` of full excursion.
* **the depth at keygroup 153 is not optional.** §144 measured AKAI's own
  import defaulting 151/152/153 to zero, so an envelope written without it
  modulates nothing -- silent in precisely the way the fixed default was, and
  indistinguishable from not having done the work. The regression test asserts
  the routing separately for that reason and was confirmed to fail without it.
* **written only where the source has one.** Seven of the ten presets have no
  filter envelope; they keep neutral defaults rather than being handed one.

**Known limit, stated rather than hidden:** a 30 ms filter attack wants a byte
below the fitted floor and clamps to ATTAK2 40, about 66 ms. Slower than asked
by roughly 2x on fast attacks. That is the refusal-to-extrapolate rule this
project applies everywhere else, and the fix is a measurement below 40 rather
than a formula.

**Not yet heard on hardware.** The disc must be rebuilt and reloaded before
anyone knows whether 20 dB came back.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
