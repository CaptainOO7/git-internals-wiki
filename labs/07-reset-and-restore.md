# Lab 07 — Reset, Restore and the Three-Tree Model

**Status:** Experiments 1–6 verified, 2026-12-05–06. Complete.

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


## Experiment 2 — Mixed reset (verified)

Restored baseline with git reset --soft ORIG_HEAD, then ran git reset --mixed 'HEAD^'. HEAD remained symbolic to reset-lab; tip moved from 6652915db7c886b009c26819f23ec87772c33354 to 1a901c63a8384c2cad0c0cea599b61f869166b98. Other refs unchanged.

Actual evidence:
- Index entries: 5 → 4; mainline.txt removed from Index.
- Raw Index SHA-1: 8600fb1eb9f4545dfdf4f8a0fce9d065915cd6ac → 52dadc78ca2cd2761f1faea2a79054f1806f7eb3.
- mainline.txt raw SHA-1 unchanged: dc9c11845636dd892f965c3da15a611f73756d1d.
- Both staged and unstaged tracked diffs empty; status: `?? mainline.txt`.
- ORIG_HEAD: 6652915db7c886b009c26819f23ec87772c33354.
- 25 loose objects, 100 KiB, no packs, unchanged.

Finding: mixed reset moves the current branch and resets the Index while preserving Working Tree contents. The file becomes untracked because its Index entry is removed.

## Experiment 3 — Hard reset (verified)

Restored baseline with git reset --mixed main; confirmed clean status on reset-lab. Ran git reset --hard 'HEAD^'.

Actual evidence:
- HEAD: 6652915db7c886b009c26819f23ec87772c33354 → 1a901c63a8384c2cad0c0cea599b61f869166b98; symbolic HEAD and other branches unchanged.
- Index entries: 5 → 4.
- Index SHA-1: e3d15a084b97186d2c01fcb8b6b968f60891ed7f → 3ef80369b454fba7ab6fc363e3ac3e6112f2b0e1.
- mainline.txt does not exist in Working Tree.
- git cat-file -t 998a995816a68b2f702ab53c30c9a1960a8d318a returned blob; payload: Mainline update.
- ORIG_HEAD: 6652915db7c886b009c26819f23ec87772c33354.
- 25 loose objects, 100 KiB, unchanged; clean status.

Finding: hard reset updates branch, Index and tracked Working Tree. The removed file's Blob survives through main. Never-stored overwritten content is not necessarily recoverable. Mixed and hard reset produced identical logical Index entries but different physical checksums; exact differing fields were not decoded.

## Experiment 4 — Path-specific reset (verified)

At clean reset-lab (1a901c63a8384c2cad0c0cea599b61f869166b98), wrote 'Path-specific reset experiment' plus newline to a.txt, staged it, then ran git reset HEAD -- a.txt.

Actual evidence:
- Original Blob: 8f14ffa56a7df40928634c7f467c952d7900c83f (hello git modified).
- Staged Blob: ea0ad411b55a52ac7ef5d50ed2d12a0d1dc77ccd.
- After reset Index entry: 100644 8f14ffa56a7df40928634c7f467c952d7900c83f 0 a.txt.
- Index SHA-1: e1ee0d0901aaf034f650ea538674c9debf54c6b8 → ecec47d65f2bdd45fb1ee4723bed70f4b540450e.
- Working Tree SHA-1 unchanged: 3bb9b826a967edf9b2836f116de13b3cd92b8aea.
- Status: `M  a.txt` → ` M a.txt`; staged diff empty, unstaged diff M a.txt.
- All branch refs and HEAD unchanged.
- Object count 25 → 26 on staging, then remained 26 (104 KiB) after reset.

Finding: path-specific reset updates selected Index entries from the source tree without moving refs or changing Working Tree contents. Status columns compare HEAD/Index and Index/Working Tree respectively.

## Experiment 5 — Working Tree restore (verified)

Ran git restore -- a.txt from the previous state.

Actual evidence:
- HEAD and all refs unchanged; Index entry unchanged at 8f14ffa56a7df40928634c7f467c952d7900c83f.
- Index SHA-1: ecec47d65f2bdd45fb1ee4723bed70f4b540450e → e3f13f30341cd79932e7f9dd9d56a8d47c065fb9.
- Working Tree SHA-1: 3bb9b826a967edf9b2836f116de13b3cd92b8aea → 93513cb57cbfae23a81fe14612fa5ac5a25e8bfc.
- Restored content: hello git modified. git hash-object a.txt returned 8f14ffa56a7df40928634c7f467c952d7900c83f.
- cat-file confirmed experimental Blob still exists with payload Path-specific reset experiment.
- 26 loose objects, 104 KiB; clean status.

git fsck --unreachable --no-reflogs:
```text
unreachable blob c5acf24b3c00fcc2066cc29e25a6b9a2e1d46eba
unreachable blob ea0ad411b55a52ac7ef5d50ed2d12a0d1dc77ccd
unreachable tree 2db6464748c63e4c37e7bdf555db61fc528857f0
unreachable tree 6ebd67f05cb4f76ec4b496e157e8358cb2d7a3e5
unreachable tree 730b79ad0493ae54dcc3589ca6c0ff4951cb5bc4
```

Finding: restore preserves the logical Index entry but may refresh serialized metadata; exact changed fields were not decoded. A staged-but-never-committed Blob can survive as unreachable. Because HEAD and Index were identical, this experiment alone did not distinguish the restore source.

## Experiment 6 — Distinct restore sources and destinations (verified 2026-12-06)

Constructed three versions of a.txt:
- A: hello git modified (8f14ffa56a7df40928634c7f467c952d7900c83f).
- B: Path-specific reset experiment (ea0ad411b55a52ac7ef5d50ed2d12a0d1dc77ccd), staged again.
- C: Unstaged working tree version, never staged in this experiment.

Actual sequential results from git show HEAD:a.txt, git show :a.txt, cat a.txt and git status:

| Operation | HEAD | Index | Working Tree | Short status |
|---|---|---|---|---|
| Setup | A | B | C | MM a.txt |
| git restore -- a.txt | A | B | B | M (first column) |
| git restore --staged -- a.txt | A | A | B | M (second column) |
| git restore --source=HEAD --staged --worktree -- a.txt | A | A | A | Clean |

Index entry was B for the first two states, A for the last two (mode 100644, stage 0). Every state had 26 loose objects, 104 KiB, no packs. Final refs:
```text
8873a461e90d8c116e0e8276d6acc9bce1144648 refs/heads/feature
6652915db7c886b009c26819f23ec87772c33354 refs/heads/main
68c4b71c0b9362f97830b96dd588b0fa3ff4bc4b refs/heads/recovered
1a901c63a8384c2cad0c0cea599b61f869166b98 refs/heads/reset-lab
```

Finding: default restore copies Index to Working Tree; staged restore defaults to HEAD as source; both destinations can be selected explicitly. No refs move. Re-staging B reused the existing Blob despite its prior unreachability. C was overwritten without any new object allocation.

## Final verified model

| Operation | Current branch ref | Index | Working Tree |
|---|---|---|---|
| reset --soft COMMIT | Update | Preserve | Preserve |
| reset --mixed COMMIT | Update | Update | Preserve |
| reset --hard COMMIT | Update | Update | Update |
| reset COMMIT -- PATH | Preserve | Update path | Preserve |
| restore PATH | Preserve | Preserve logical entry | Update from Index |
| restore --staged PATH | Preserve | Update from HEAD | Preserve |
| restore --source=HEAD --staged --worktree PATH | Preserve | Update path | Update path |

All six experiments verified. Preserve unreachable lab artifacts for Lab 10. Evidence is transcribed with repetitive statistics omitted.
