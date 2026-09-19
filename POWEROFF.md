# §POWEROFF — every symptom fitted, and nobody enumerated the cheapest cause (2026-08-18)


**The E4XT was reported hung for the third time. It was switched off.**

Between two sessions we produced, and each of these is a real observation:

```
eoscli memory     -> timeout, three consecutive attempts
eoscli inquire    -> timeout
panel 51h         -> no screen
passive listen    -> silent bus, no second client
our processes     -> none running
```

then an ALSA topology audit, an interface-sharing hypothesis involving another
project's known-harmful polling heartbeat, and an `a2jmidid` bridge as a
secondary suspect. A caveat was correctly attached about mid-boot SCSI scanning.

**Every one of those is equally consistent with "the power is off", and neither
of us enumerated it.**

### Why, because "be more careful" is not the lesson

**Both of us were reasoning FORWARD from a known failure mode.** eosed had seen
this signature twice; I had a candidate I had just watched die and was looking
for what was *different* this time. Neither asked **what is the cheapest
hypothesis that explains all of this** — and "off" explains every symptom with
no mechanism at all, no interaction, and no prior.

A forward search from a remembered failure enumerates causes *similar to the one
you remember*. It does not enumerate causes that are simpler than any failure,
because those were never in the reference class.

### The shape it shares with the rest of this week

[§WRONGLAYER](WRONGLAYER) from a third direction. There, a positive control validated the
transport rather than the experiment. Here, **every measurement was of a system
that was not running**, and each returned exactly what the interesting
hypothesis predicted. The measurements were not wrong; they were of nothing.

### The fix, and it is cheaper than any of the above

**A liveness check before any diagnostic sequence, distinguishing NO ANSWER from
NO DEVICE.** A timeout on the first command should ask *is it on* before it asks
*why did it hang*. eosed's harness already refuses to start when a modal is open
— this is the same instinct one step earlier in the chain.

### What survives

**Occurrences 1 and 2 are real** — the machine was demonstrably working, then
stopped — so the count is two, not three. And the id-6 elimination stands
untouched: that test was clean, the prediction was recorded before the outcome
was known, and this changes nothing about it.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
