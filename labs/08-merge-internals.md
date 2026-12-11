# Lab 08 — Merge Internals

**Status:** Seven core experiments and one supplementary experiment verified, December 2026. Environment: Apple Git 2.54.0, macOS, SHA-1 sandbox. Evidence transcribed from actual terminal output; repetitive statistics omitted.

## Experiment 1 — Fast-forward
Created ff-lab at 1a901c63a8384c2cad0c0cea599b61f869166b98; git merge-base --is-ancestor HEAD feature succeeded. git merge --ff-only feature advanced ff-lab to 8873a461e90d8c116e0e8276d6acc9bce1144648. HEAD remained symbolic, other branches unchanged. Index 4 → 5 entries, feature.txt (fb6623c706b81530b05b4327b97cc3c7fb4cd4c8) materialized. Existing commit tree 983e6f083ba4238bed03329032d74f7ccfe649fb, sole parent 1a901c6. Count 26, 104 KiB unchanged. Reflog: merge feature: Fast-forward. Clean status. No new objects observed.

## Experiment 2 — Three-way merge without commit
Created merge-lab from main. Base 1a901c63a8384c2cad0c0cea599b61f869166b98; ours 6652915db7c886b009c26819f23ec87772c33354; theirs 8873a461e90d8c116e0e8276d6acc9bce1144648. Base-to-ours added mainline.txt; base-to-theirs added feature.txt. Ran git merge --no-ff --no-commit feature. HEAD and refs unchanged; Index 5 → 6 stage-0 entries; both files present, only feature.txt staged relative to HEAD. MERGE_HEAD=theirs, ORIG_HEAD=ours, MERGE_MODE=no-ff, MERGE_MSG=Merge branch 'feature' into merge-lab. AUTO_MERGE=02380c448db69901f7d0265a6f2e7fbb84dd7d97. Inventory identified exactly one new object: that Tree, 206 bytes. Count 26 → 27, 104 → 108 KiB. No new Commit.

## Experiment 3 — Merge Commit
AUTO_MERGE was a Tree, 206 bytes, with entries:
```
100644 blob 8f14ffa56a7df40928634c7f467c952d7900c83f a.txt
100644 blob 8d0e41234f24b6da002d962a26c2495ea16a425f b.txt
040000 tree 5c1ca5a8a11633f36994d47f8902c9f4322de773 docs
100644 blob fb6623c706b81530b05b4327b97cc3c7fb4cd4c8 feature.txt
100644 blob 998a995816a68b2f702ab53c30c9a1960a8d318a mainline.txt
040000 tree b1a5c2dd44efc30d828dbe98bacc2c155321f40e src
```
Cached diff against AUTO_MERGE empty. git commit --no-edit created f368a3477310d1602238f21d70d7d04d5b835180 (312 bytes):
```
tree 02380c448db69901f7d0265a6f2e7fbb84dd7d97
parent 6652915db7c886b009c26819f23ec87772c33354
parent 8873a461e90d8c116e0e8276d6acc9bce1144648
author Git Internals Lab <lab@example.invalid> 1796554936 +0800
committer Git Internals Lab <lab@example.invalid> 1796554936 +0800

Merge branch 'feature' into merge-lab
```
Verified parent ordering and Tree reuse. Only merge-lab moved; MERGE_HEAD, MERGE_MSG, MERGE_MODE, AUTO_MERGE removed; ORIG_HEAD retained. Count 27 → 28, 112 KiB. Clean status.

## Experiment 4 — Conflicting merge
Created conflict-ours (82839e441464a252668579443021f2d3b72613dc) and conflict-theirs (eb547efae95c50ae4ecd06e787db6df08ba9f4fe) from base 1a901c6. Replaced a.txt with hello from ours / hello from theirs respectively, each with newline. Count 28 → 34 after setup. On conflict-ours, git merge --no-ff --no-commit conflict-theirs exited 1. HEAD unchanged, MERGE_HEAD=theirs, ORIG_HEAD=ours, MERGE_MODE=no-ff, MERGE_MSG included conflict pathname. Index:
```
100644 8f14ffa56a7df40928634c7f467c952d7900c83f 1 a.txt
100644 7a89e09d7eeb8c599e6daa81525d532fa63e9655 2 a.txt
100644 a423059735120a981c1ef537137341e8c2c6feef 3 a.txt
100644 8d0e41234f24b6da002d962a26c2495ea16a425f 0 b.txt
100644 25f8d456418b555cb9ee864a8ebbfd908b96e3ee 0 docs/README.md
100644 4963088fd7686c29e425006dfe1ea973c2a2f060 0 src/main.py
```
AUTO_MERGE Tree 1de34aefda501b8f30dd986542eccb63a8e20b3a (127 bytes) references conflict-marker Blob e328442c093d3b385a5434a1b6ad10c24ef12503 (79 bytes):
```
<<<<<<< HEAD
hello from ours
=======
hello from theirs
>>>>>>> conflict-theirs
```
Inventory: exactly those two new objects; count 34 → 36, 144 KiB. No Merge Commit.

## Experiment 5 — Binary Index
Independent Python struct decoder verified DIRC v2, 6 entries, 551 bytes, SHA-1 checksum c394893e2cbd98eea8dcf9dca9b498b8eeaf6387 (stored and computed match).
| Offset | Path | Stage | Flags | Bytes |
|---:|---|---:|---|---:|
| 12 | a.txt | 1 | 0x1005 | 72 |
| 84 | a.txt | 2 | 0x2005 | 72 |
| 156 | a.txt | 3 | 0x3005 | 72 |
| 228 | b.txt | 0 | 0x0005 | 72 |
| 300 | docs/README.md | 0 | 0x000e | 80 |
| 380 | src/main.py | 0 | 0x000b | 80 |

12-byte header + 448 bytes entries + 8-byte TREE extension header + 63-byte payload + 20-byte checksum = 551. Stage = (flags >> 12) & 3. Binary OIDs matched Experiment 4. TREE extension internal records not decoded. git show :1:a.txt, :2:a.txt, :3:a.txt returned base, ours, theirs; :0:a.txt failed (128). git hash-object a.txt matched AUTO_MERGE:a.txt; diff against AUTO_MERGE empty. git write-tree failed with three unmerged entries and exit 128. Count remained 36.

## Experiment 6 — Resolution and completion
Edited a.txt to hello from both plus newline. Status UU; three stages retained; diff against AUTO_MERGE showed marker removal and new hash cf5393d, count 36. git add a.txt replaced stages 1–3 with stage 0 cf5393dffe380bba1df00c35d4c2ce093b2d4c48 (16-byte Blob), count 37. AUTO_MERGE unchanged. git write-tree created b09f581ce88f39bb8e14be6fb84d1777a1e2cf95 (127-byte Tree), count 38. Other Tree entries reused. git commit --no-edit created 667d061443d9e94ce3468812446edaf95db07967 (346 bytes), count 39, 156 KiB:
```
tree b09f581ce88f39bb8e14be6fb84d1777a1e2cf95
parent 82839e441464a252668579443021f2d3b72613dc
parent eb547efae95c50ae4ecd06e787db6df08ba9f4fe
author Git Internals Lab <lab@example.invalid> 1796798909 +0800
committer Git Internals Lab <lab@example.invalid> 1796798909 +0800

Merge branch 'conflict-theirs' into conflict-ours

# Conflicts:
#	a.txt
```
Resolved Tree reused. Merge metadata removed except ORIG_HEAD. Original automatic Tree and Blob remained stored and were reported unreachable by fsck --unreachable --no-reflogs. Clean status.

## Experiment 7 — Abort
Created abort-lab at 82839e441464a252668579443021f2d3b72613dc, clean baseline. Repeated merge with git -c rerere.enabled=false merge --no-ff --no-commit conflict-theirs; exit 1. Same three stages, same AUTO_MERGE Tree and marker Blob as Experiment 4. No new objects. git merge --abort restored stage-0 ours and all four logical Index entries (empty diff), a.txt content hello from ours. Raw a.txt SHA-1 unchanged bbe51782c5855aaad84ca4e77dadb4b2836120b2. Index SHA-1 changed 1f045de2e00811600a868d28b277ee11a12780bc → 62ba94411f3c502eb65f5cac3f8bc501ea966fd6; exact fields not decoded. HEAD remained symbolic to abort-lab at original OID. All branch refs unchanged. MERGE_HEAD, MERGE_MSG, MERGE_MODE, AUTO_MERGE absent; ORIG_HEAD retained at ours. Reflog: 82839e4 HEAD@{0}: reset: moving to HEAD. Inventory comparison: no additions or removals during abort. Count 39, 156 KiB throughout. Clean status. Limitation: repeated merge reused objects, so this does not independently test newly allocated objects during a first-time aborted merge.

## Final unreachable inventory (excluding reflogs)
```
unreachable tree 1de34aefda501b8f30dd986542eccb63a8e20b3a
unreachable tree 2db6464748c63e4c37e7bdf555db61fc528857f0
unreachable blob c5acf24b3c00fcc2066cc29e25a6b9a2e1d46eba
unreachable blob e328442c093d3b385a5434a1b6ad10c24ef12503
unreachable blob ea0ad411b55a52ac7ef5d50ed2d12a0d1dc77ccd
unreachable tree 6ebd67f05cb4f76ec4b496e157e8358cb2d7a3e5
unreachable tree 730b79ad0493ae54dcc3589ca6c0ff4951cb5bc4
```
Preserve for Lab 10.

## Conclusions
Fast-forward advances a reference and materializes an existing snapshot. Non-fast-forward merge separates snapshot integration from history integration. The Index supports unresolved alternatives via stages 1–3; staging a resolution replaces them with stage 0. A Merge Commit is an ordinary Commit with ordered multiple parents. AUTO_MERGE records the automatic result in the tested ort behavior. Abort restores relevant mutable state, not a byte-for-byte repository rollback.


## Supplementary Experiment 8 — Standalone three-way text merge (2026-12-11)

Extracted base (8f14ffa56a7df40928634c7f467c952d7900c83f), ours (7a89e09d7eeb8c599e6daa81525d532fa63e9655), and theirs (a423059735120a981c1ef537137341e8c2c6feef) into temporary files. Both base-relative diffs replaced the sole line with different content. Ran:

```sh
git merge-file -p -L HEAD -L BASE -L conflict-theirs ours.txt base.txt theirs.txt
```

Actual exit code: 1. Output:
```text
<<<<<<< HEAD
hello from ours
=======
hello from theirs
>>>>>>> conflict-theirs
```

git hash-object of the result (without -w) returned e328442c093d3b385a5434a1b6ad10c24ef12503, exactly matching the automatic conflict-marker Blob from Experiment 4. Object count remained 39, allocated storage 156 KiB, no packs; status clean on abort-lab.

Conclusion: three-way text merging can operate on three ordinary files independently of repository history and Index state. Both edits replace the same base region incompatibly. Matching output demonstrates equivalent results for this input, not proof that all merge options or internal algorithm paths are identical. Modern ort defaults to histogram diff; ordinary git diff defaults to Myers. The low-level text merge implementation is in xdiff/xmerge.c (xdl_merge). Structural conflicts and semantic program errors are distinct from text conflicts. Exact Index bytes and all refs were not independently compared in this supplementary experiment.
