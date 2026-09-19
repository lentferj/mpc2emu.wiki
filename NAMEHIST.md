# §NAMEHIST — the one published commit message that still names a preset


**The fix is a force-push and it is deliberately not being applied.** Recorded so
the decision is visible rather than inferred.

**If it is ever revisited**, the operation is a message-only rewrite across the
whole history rather than the unpushed range:

```
  git filter-branch -f --msg-filter '<substitution>' -- --all
```

**Verify it the way the 2026-09-11 rewrite was verified**, because a message
filter that touches trees is a much worse outcome than the problem:

```
  git branch backup-before-rewrite          # before anything
  git diff backup-before-rewrite HEAD       # MUST be empty: messages only
```

That check caught nothing on 2026-09-11 and was still the right thing to run —
it is what licenses the claim that only messages moved.

**Then re-scan, and scan the rewrite's own commit too.** The 2026-09-11 pass
produced a commit whose message quoted the very names it was removing, in the
course of documenting how to find them. It was caught by re-running the scan
after the rewrite rather than before; **a name-removal commit is a likely place
for the names to survive**, and the details belong in the gitignored map, not in
the message.

**Cost of not fixing it:** one preset name is discoverable in public history. The
tracked tree and every unpushed message are clean, so nothing new is being added.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
