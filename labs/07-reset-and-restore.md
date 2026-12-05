# Lab 07 — Reset, Restore and the Three-Tree Model

**Status:** Experiment 1 verified on 2026-12-05; further reset and restore experiments pending publication.

## Experiment 1 — Soft reset

Question: Does soft reset change only the current branch tip, preserving the Index and Working Tree? Hypothesis: HEAD remains symbolic, branch advances backward, Index and file checksums unchanged, object count unchanged.

Setup: git switch -c reset-lab main. Existing branches preserved:
- main: 6652915db7c886b009c26819f23ec87772c33354
- feature: 8873a461e90d8c116e0e8276d6acc9bce1144648
- recovered: 68c4b71c0b9362f97830b96dd588b0fa3ff4bc4b

Command: `git reset --soft 'HEAD^'`.

### Actual evidence

Before and after raw HEAD: `ref: refs/heads/reset-lab`.
reset-lab before: 6652915db7c886b009c26819f23ec87772c33354
reset-lab after: 1a901c63a8384c2cad0c0cea599b61f869166b98
Other branch tips unchanged.

Index entries before and after (mode 100644, stage 0):
```text
8f14ffa56a7df40928634c7f467c952d7900c83f a.txt
8d0e41234f24b6da002d962a26c2495ea16a425f b.txt
25f8d456418b555cb9ee864a8ebbfd908b96e3ee docs/README.md
998a995816a68b2f702ab53c30c9a1960a8d318a mainline.txt
4963088fd7686c29e425006dfe1ea973c2a2f060 src/main.py
```

Raw file SHA-1 checksums before and after were identical:
```text
8600fb1eb9f4545dfdf4f8a0fce9d065915cd6ac  .git/index
dc9c11845636dd892f965c3da15a611f73756d1d  mainline.txt
```

```text
=== Staged changes ===
A	mainline.txt

=== Unstaged changes ===

=== ORIG_HEAD ===
6652915db7c886b009c26819f23ec87772c33354

=== Object database ===
count: 25
size: 100
in-pack: 0
packs: 0
size-pack: 0
prune-packable: 0
garbage: 0
size-garbage: 0

=== Repository status ===
## reset-lab
A  mainline.txt
```
Object count and size were identical before and after.

### Findings

All hypotheses supported. Soft reset moved the current branch reference but did not alter the serialized Index or inspected Working Tree file contents. The staged addition arose from changing the HEAD comparison baseline, not adding an Index entry. ORIG_HEAD records the previous tip and may be overwritten by subsequent operations. The raw file checksums are not Git typed object IDs.

Next: compare mixed and hard reset from the same baseline. Preserve original branches and local ignored tooling.
