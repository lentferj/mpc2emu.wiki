# §ENV2FLOOR — the filter envelope cannot attack faster than 66 ms, and that is the missing "snap" (2026-08-22)


**Found by resolving the attack transient at 20 ms instead of 100 ms.** The
contour comparison in [§ENV2CONTOUR](ENV2CONTOUR) showed program 2 anticorrelating with its
source in both builds. At finer resolution the reason is plain — the two are
doing opposite things in the first 200 ms:

    first 320 ms, centroid Hz, 20 ms steps
                     0   20   40   60   80  100  120  140  160  180  200  220  240  260  280  300
    AKAI new p2    227  225  225  227  226  223  222  228  239  242  240  245  261  277  277  266
    E4XT src3      318  299  290  289  294  295  283  269  269  272  267  258  254  258  265  271

**The E4XT is open at note-on and closes. The AKAI sits flat for ~140 ms and
then opens.** Program 0 shows the same lateness in a milder form.

### The cause is our own clamp, not the machine

`_env2_stage_byte()` clamps the byte it computes into the fitted range of the
measured law, and all three envelope-2 laws are fitted from **byte 40 upward**:

    AKAI_ENV2_ATTACK  = (0.001363, 0.09703, 40, 85)
    AKAI_ENV2_DECAY   = (0.002464, 0.09844, 40, 80)
    AKAI_ENV2_RELEASE = (0.001344, 0.09692, 40, 80)

Byte 40 is **66 ms** for a full traverse — the *fastest* time the fitted range
can express. So a source asking for an instant filter attack gets 66 ms, and one
asking for 1 ms gets 66 ms. Every one of these presets asks for instant: eosed's
device dump shows `Atk1 rate 0` and `Dcy1 rate 0`, so the E4XT's filter envelope
reaches full immediately.

**This is what Jan heard.** His remark on program 1 was *"similar, but no filter
'snap' at the beginning?"* — the snap is the attack, and it is floored.

Wiring the envelope ([§ENV2CONTOUR](ENV2CONTOUR)) fixed the sweep's overall shape, which is why
programs 0 and 1 improved so much. It could not fix the snap, because the snap
was never reachable.

### What is not yet known

**Whether bytes below 40 work on the machine.** The law was *fitted* over 40–85;
below that is unmeasured, not established as invalid. Extrapolating the
exponential gives byte 0 ≈ 1.4 ms and byte 20 ≈ 9.5 ms, but §146 already showed
one of these laws departing from its own fit near an edge, so extrapolation is
exactly what should not be trusted here.

The question for hardware is narrow: **does ATTAK2 below 40 produce a faster
attack, or does the machine floor it too?** If it does, the clamp should follow
the machine rather than the fit, and the fix is one line. If the machine floors
it as well, then 66 ms is a real limit of the S3000XL and the snap is simply not
expressible — which is worth knowing and recording rather than chasing.

This ranks above the depth constant. A depth error scales a contour; this
inverts one.

### STILL OPEN — the first answer was withdrawn by its author (2026-08-22)

s3ked reported "not floored, fast attacks reachable below byte 40" and then
**withdrew the half the clamp decision rests on**, unprompted:

* **"the field is live and slow values are slow" STANDS.** `ATTAK2` 70 rose 44.7
  → 64.4 dB over 540 ms, monotonically — and a chirp artefact oscillates rather
  than rising monotonically, so the Schroeder source cannot have manufactured it.
* **"0 is faster than 40" DOES NOT STAND.** That comparison was read off data
  visibly oscillating between 28 and 44 dB, on the Schroeder complex, which
  [§NOISESRC](NOISESRC) establishes cannot support a time-resolved measurement at all.

**Nothing shipped on it.** `_env2_stage_byte`'s clamp is untouched; the only
commit to that writer today was the stereo feature. So the correction costs
nothing but the note.

The measurement then failed to reproduce at all: with FILTERTOP and TC10 loaded
together and PRGNUM 70 and 50 configured identically over SysEx, **neither
swept — including the program that had swept earlier the same evening.** That
also exonerates our noise disc: not the loop, not the one-shot-versus-looped
difference, not anything in the program bytes.

So the clamp question is **open again**, and the honest state is: our 66 ms floor
is a fact about our code, and whether the machine shares it is unknown.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
