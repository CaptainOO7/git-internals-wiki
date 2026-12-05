# Lab 05 — Commit Identity and DAG

**Status:** First Commit verified; unexpected object count under investigation.

## Baseline

- SHA-1 object format; Apple Git 2.54.0 on macOS.
- Current staged root Tree is `3c85273ac17a0dac3c955cfabe15cdbe960e1c48`.
- Object database has 11 loose objects: six Blobs and five Trees (including prior snapshots), zero Commits.
- `HEAD` points symbolically to unborn `refs/heads/main`.
- Index contains paths `a.txt`, `b.txt`, `docs/README.md`, and `src/main.py`.

## Questions to investigate

1. Does the first `git commit` reuse the existing root Tree, or create a new Tree?
2. How is a Commit object encoded, and what inputs contribute to its OID?
3. What does a root Commit contain when it has no `parent` line?
4. How does the unborn `main` transition into a resolvable branch reference?
5. What changes in `HEAD`, branch ref, reflog, Index, and Working Tree?
6. Does a second Commit hold a `parent` OID pointing to the first?
7. Can two Commits reference the same Tree yet have different OIDs?

## Hypotheses — First Commit

- H1: Git reuses the already-computed root Tree `3c85273ac17a0dac3c955cfabe15cdbe960e1c48`.
- H2: One new Commit object is added if no snapshot content changes.
- H3: The initial Commit has no parent.
- H4: `refs/heads/main` begins pointing at the new Commit; `HEAD` remains a symbolic reference to that branch.
- H5: With no further edits, staged additions become clean after commit.

## Evidence

**Pending user terminal output.** The hypotheses above are not yet verified.


## Experiment 1 — First Commit (verified 2026-12-05)

The user's terminal screen was cleared after the commit, so we recovered state using read-only `git log`, `cat-file`, `rev-parse`, `show-ref`, `count-objects`, and `status` commands.

### Actual terminal evidence

```text
=== Commit history ===
commit 0191870848c0a95dd27965b3c445263b949d3ef8 (HEAD -> main)
Author:     Git Internals Lab <lab@example.invalid>
AuthorDate: Sat Dec 5 11:07:49 2026 +0800
Commit:     Git Internals Lab <lab@example.invalid>
CommitDate: Sat Dec 5 11:07:49 2026 +0800

    Initial snapshot

=== Commit object ===
tree 3c85273ac17a0dac3c955cfabe15cdbe960e1c48
author Git Internals Lab <lab@example.invalid> 1796440069 +0800
committer Git Internals Lab <lab@example.invalid> 1796440069 +0800

Initial snapshot

=== Commit Tree ===
3c85273ac17a0dac3c955cfabe15cdbe960e1c48

=== HEAD and branch ref ===
ref: refs/heads/main
0191870848c0a95dd27965b3c445263b949d3ef8 refs/heads/main

=== Object database ===
count: 23
size: 92
in-pack: 0
packs: 0
size-pack: 0
prune-packable: 0
garbage: 0
size-garbage: 0

=== Working Tree status ===
## main
?? git-watch.py
```

### Findings

- **H1 verified:** Commit's root Tree is exactly the pre-existing `3c85273ac17a0dac3c955cfabe15cdbe960e1c48`.
- **H3 verified:** This root Commit has no `parent` line.
- **H4 verified:** `HEAD` remains symbolic (`ref: refs/heads/main`) and `main` now points to `0191870848c0a95dd27965b3c445263b949d3ef8`.
- **H5 qualified:** All staged tracked changes are committed; `git-watch.py` is untracked, so the full Working Tree is not clean.
- **H2 not verified:** Object count is 23, versus 11 in the prior experiment. The intervening 12-object increase is not explained by the captured evidence; do not assume `git commit` itself created all 12. Further object inventory is required.

### Next inspection

Inventory loose-object types and IDs, compare to the known objects, inspect `git log --all` and reflog, without modifying the repo. Then decode the Commit's raw bytes independently.
