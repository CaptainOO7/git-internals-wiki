# Lab 05 — Commit Identity and DAG

**Status:** Questions and hypotheses prepared; no Commit experiment executed yet.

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
