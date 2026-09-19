# §ANCHOR — the offset is a property of the rig, not of the capture


**Status:** fixed 2026-09-04 across three rigs (mpc2emu, eosed, k2kremote).

The comb anchor converts MIDI clock to audio clock. Everything windowed depends
on it, and on 2026-09-04 it was wrong in three independent ways at once.

### 1. It scored the HOLD, so percussive material anchored on noise

The window was `[t_on+0.3, t_off-0.1]` — about a second of sustain. For a
sustained note that is sharply peaked at the true offset; for a percussive one,
whose energy is all in the first 100 ms, the window does not even open until
the note is over, the sum is nearly identical wherever it sits, and the maximum
is chosen by noise. Measured on our own source captures, **19 of 66 anchors
were wrong**, the whole drum probe scattering **0.000–3.925 s** against a true
1.53. eosed found the same on the E4XT independently.

**Fix:** score the attack, `[t_on+0.02, t_on+0.15]`. A short window is sharply
peaked for percussive *and* sustained material; the long one was only ever
right for half of it.

### 2. It was systematically 0.3 s early on EVERY capture, including healthy ones

Maximising a window that opens at `t_on+0.3` aligns the *window* with the
sound, so the returned offset is 0.3 s early — on the well-behaved captures
too. The median moved **1.235 → 1.540 s** when scoring switched to the attack.

The symptom was an attack window reading **−72 to −121 dB**: it was landing
*before the note*. That was reported to two peer sessions as "slow attacks in
the material — some programs are still rising at 0.4–0.85 s". It was not
material, it was arithmetic, and it is withdrawn. With the anchor corrected
every program decays monotonically:

    ch10 key 84  attack BEFORE -121.03 dB   AFTER -23.05 dB

### 3. MARGIN DOES NOT DETECT THE FAILURE THAT MATTERS

Both rigs reported a lock margin on the principle that a weak lock should be a
visible number. It does not discriminate:

    ours:   worst anchor margin 15.3   healthy captures down to 1.5
    eosed:  7 of 12 bad anchors carry margins ABOVE a healthy capture's 42

Margin detects **"nothing to lock onto"** — it correctly flagged all five
floored P004 captures at 1.1 — and is **blind to "locked hard onto the wrong
offset"**, which is the failure that produces confident wrong numbers. A margin
gate passes exactly the captures you need it to catch.

### The fix that works: use the rig as a prior on the material

The MIDI-to-audio offset is JACK period plus interface plus MIDI transport. It
is a property of the **rig**, constant within a session, and nothing about the
material should move it:

    ours:   1.535 s  sd 68 ms over 52 clustered captures
    eosed:  1.200 s  sd 42 ms over 49 of 61

So: fit every capture freely, take the robust median of those that agree, then
**re-fit each capture constrained to ±0.15 s around it**. That rescued **14**
captures here and **11** on the E4XT, including one nine-tooth comb with a
strong margin that was confidently wrong. The prior is far stronger than any
single capture's comb and it is physically justified, not a smoothing trick.

### What the error did and did not corrupt (eosed's separation, and it is the useful one)

**A uniform anchor error shifts every cell in a capture equally, so the SLOPE
survives it.** Zero of 61 E4XT captures moved by more than 1 dB in velocity
swing after refitting. The error corrupted **every claim about when energy
arrives** and **no claim about how level tracks velocity**. Keep those classes
separate when auditing a result against a suspect anchor.

### Why printing the intermediate was necessary and not sufficient

The rule from Monday — the quantity a function invents must be visible or its
failure looks like a result — is what surfaced this. But eosed'a kit sample's samples against the MPC project's own folder
scored **1 of 16** and looked like proof that the machine was playing a
different kit variant than the one we converted — a wrong-subject conclusion
that would have invalidated the whole drum column. It is right by luck in this
kit, because these names differ in their tails; two names sharing a 16-char
tail and differing at the front would collide silently.

**Check before fixing:** whether the tail is deliberate somewhere downstream
(a `[-16:]` chosen because MPC names are prefixed by category, so the tail is
the distinctive half) or an accident. If deliberate it needs a comment saying
so; if accidental it needs to be `[:16]` and a collision test.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
