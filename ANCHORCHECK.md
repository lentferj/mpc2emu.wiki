# §ANCHORCHECK — a flat signal cannot catch a late anchor


**Demonstrated on hardware by `eosed`, 2026-09-05, on a control capture rather
than argued from theory.** This is a companion to [§ANCHOR](ANCHOR): that section says
where to take the anchor from, this one says how to know you got it right.

The obvious sanity check on an attack measurement is *"the instant-attack
preset must come out instant; if it does not, the anchor is wrong."* **That
check is one-sided, and it is blind in the direction that does damage.**

Moving the anchor deliberately on an instant-attack capture, and asking that
question at each offset (first 100 ms bins relative to the note's asymptote):

    offset error    bin1    bin2    bin3    verdict
      -0.30 s      -39.2   -38.6   -38.7    caught
      -0.10 s      -38.7     0.0    -0.1    caught
       0.00          0.0    -0.1    -0.4    "instant"
      +0.10         -0.1    -0.4    -1.0    "instant"   <-- missed
      +0.30         -1.0    -1.3    -1.8    "instant"   <-- missed
      +0.60         -2.0    -2.3    -2.7    "instant"   <-- missed
      +1.00         -3.5    -4.1    -4.3    caught

**An early anchor is caught at 0.10 s; a late one passes to about 0.60 s.**
This is by construction and not bad luck: *after an instant onset the signal is
flat, so starting the window late simply lands on more of the same.* A
featureless signal cannot report that you began looking at it too late.

### Why late is the direction that hurts

A late anchor skips the first Δ of every ramp, so **every attack measures
FASTER than it is** — you start partway up. And the error scales inversely with
the preset's own attack time: 0.3 s is 1.7 % of an 18 s attack and ~100 % of a
0.308 s one. **The blind spot is worst exactly where the material is most
sensitive to it**, while the instant-attack control goes on looking perfect.

### The three rules that replace it

1. **Validate on a moderate KNOWN attack, not on the instant one.** A preset
   with a known T gives a prediction to falsify, and the offset error is a
   large fraction of T rather than a small one. The instant preset can only
   ever catch the early direction.

2. **Use BOTH edges of the reference.** Note-off is a sharp falling edge and an
   independent time reference that owes nothing to the attack:
   `last_energy − first_energy` must equal the commanded hold (measured
   14.00 s against a commanded 14.0). If the edges do not bracket the hold, one
   detection is biased **and you know it before you have a curve.**

3. **Carry the reference in EVERY capture, not once for the set.** The rig
   offset was stable at 1.200 s with **40 ms sd across 52 captures** — small,
   not zero, and a single reference capture does not validate the others.
   `tests/re_banks/gen_e4xt_atkshape_bank.py` puts a fast-attack anchor zone in
   every preset on a key no subject uses, so each capture carries its own
   offset.

**And resolution: bins must be finer than the error you want to catch.** At
250 ms bins a 100 ms late anchor is invisible even on the sensitive preset.


---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
