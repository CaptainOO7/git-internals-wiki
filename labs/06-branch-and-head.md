# Lab 06 — Branch, HEAD and Reference Management

**Status:** Experiments 1–5 verified on 2026-12-05.

Environment: macOS, Apple Git 2.54.0, SHA-1, local sandbox ~/git-internals-lab. Evidence below is transcribed from user terminal output, with repetitive statistics omitted.

## Baseline

- main: 6652915db7c886b009c26819f23ec87772c33354
- feature: 8873a461e90d8c116e0e8276d6acc9bce1144648
- Shared parent: 1a901c63a8384c2cad0c0cea599b61f869166b98
- 22 loose objects, 88 KiB, no packs.

## Experiment 1 — Switching divergent branches

Question: Does switching change branch tips or allocate objects? Hypothesis: HEAD, Index and Working Tree change; tips and object count do not.

Command: `git switch feature`, with before/after `cat .git/HEAD`, `git show-ref --heads`, `git ls-files --stage`, `git count-objects -v`, and HEAD reflog.

Observed HEAD changed from `ref: refs/heads/main` to `ref: refs/heads/feature`. Both branch OIDs remained identical to baseline. Index entries (all mode 100644, stage 0):

| Path | Before | After |
|---|---|---|
| a.txt | 8f14ffa56a7df40928634c7f467c952d7900c83f | same |
| b.txt | 8d0e41234f24b6da002d962a26c2495ea16a425f | same |
| docs/README.md | 25f8d456418b555cb9ee864a8ebbfd908b96e3ee | same |
| src/main.py | 4963088fd7686c29e425006dfe1ea973c2a2f060 | same |
| mainline.txt | 998a995816a68b2f702ab53c30c9a1960a8d318a | absent |
| feature.txt | absent | fb6623c706b81530b05b4327b97cc3c7fb4cd4c8 |

Working Tree listing showed feature.txt (23 bytes), no mainline.txt, and local tooling files. Ignore rules were not inspected. Object count remained 22, size 88 KiB. Status: `## feature`. Reflog: `8873a46 HEAD@{0}: checkout: moving from main to feature`.

Finding: switching materializes the target snapshot and updates HEAD, without moving branch tips or adding permanent objects.

## Experiment 2 — Detached HEAD

Command: `git switch --detach 1a901c6`. Hypothesis: direct HEAD, unchanged branches and objects, four Index entries.

Observed:
```text
HEAD is now at 1a901c6 Update main.py to version 3
1a901c63a8384c2cad0c0cea599b61f869166b98
fatal: ref HEAD is not a symbolic ref
Exit code: 128
## HEAD (no branch)
```
Raw HEAD and rev-parse HEAD both gave the full common-parent OID. Branch tips unchanged; Index contained only a.txt, b.txt, docs/README.md, src/main.py with the same OIDs as Experiment 1. Count 22, size 88 KiB. Reflog: `1a901c6 HEAD@{0}: checkout: moving from feature to 1a901c6`. Working Tree removal of feature.txt was not directly listed.

Finding: HEAD can be a direct Commit reference; symbolic-ref fails while rev-parse succeeds.

## Experiment 3 — Commit while detached

Commands: write `Detached HEAD experiment\n` to detached.txt, git add detached.txt, git commit -m "Commit on detached HEAD" with lab author identity.

Observed:
```text
[detached HEAD 68c4b71] Commit on detached HEAD
1 file changed, 1 insertion(+)
create mode 100644 detached.txt
```
Raw HEAD: 68c4b71c0b9362f97830b96dd588b0fa3ff4bc4b
Commit payload:
```text
tree 4e8956f81d70a3d30b64281601593baebbc015a1
parent 1a901c63a8384c2cad0c0cea599b61f869166b98
author Git Internals Lab <lab@example.invalid> 1796459264 +0800
committer Git Internals Lab <lab@example.invalid> 1796459264 +0800

Commit on detached HEAD
```
Branch tips unchanged. Graph has three divergent children of 1a901c6, with HEAD directly referencing the new one. Count 25, size 100 KiB. Reflog: `68c4b71 HEAD@{0}: commit: Commit on detached HEAD`. Status: `## HEAD (no branch)`.

Finding: a branch is not required to commit; HEAD advances directly. Three additional objects are consistent with Blob, Tree and Commit (confirmed in experiments 4–5).

## Experiment 4 — Leaving detached HEAD and reachability

Command: `git switch main`, inspect log --all, cat-file, reflog and fsck with/without reflogs.

Git warned that one commit (68c4b71) was being left behind. HEAD became `ref: refs/heads/main`. The detached Commit disappeared from log --all, but cat-file -t returned commit and cat-file -p returned its unchanged payload. Count remained 25, size 100 KiB. Status: `## main`.

Reflog:
```text
6652915 HEAD@{0}: checkout: moving from 68c4b71c0b9362f97830b96dd588b0fa3ff4bc4b to main
68c4b71 HEAD@{1}: commit: Commit on detached HEAD
```

Both fsck --unreachable and fsck --unreachable --no-reflogs reported these four earlier lab objects:
```text
unreachable blob c5acf24b3c00fcc2066cc29e25a6b9a2e1d46eba
unreachable tree 2db6464748c63e4c37e7bdf555db61fc528857f0
unreachable tree 6ebd67f05cb4f76ec4b496e157e8358cb2d7a3e5
unreachable tree 730b79ad0493ae54dcc3589ca6c0ff4951cb5bc4
```
Excluding reflogs additionally reported:
```text
unreachable tree 4e8956f81d70a3d30b64281601593baebbc015a1
unreachable commit 68c4b71c0b9362f97830b96dd588b0fa3ff4bc4b
unreachable blob 2a38481ce3febdd42a132c08dfa00b54528f37bc
```

Finding: existence differs from reachability; reflogs are additional default fsck roots, alongside refs and Index. Reachability is transitive. No garbage collection performed.

## Experiment 5 — Recovering the detached Commit

Commands: git rev-parse 'HEAD@{1}', git ls-tree 68c4b71 detached.txt, git branch recovered 68c4b71c0b9362f97830b96dd588b0fa3ff4bc4b.

Observed:
```text
68c4b71c0b9362f97830b96dd588b0fa3ff4bc4b
100644 blob 2a38481ce3febdd42a132c08dfa00b54528f37bc detached.txt
ref: refs/heads/main
8873a461e90d8c116e0e8276d6acc9bce1144648 refs/heads/feature
6652915db7c886b009c26819f23ec87772c33354 refs/heads/main
68c4b71c0b9362f97830b96dd588b0fa3ff4bc4b refs/heads/recovered
```
The recovered Commit reappeared in log --all. Count remained 25, size 100 KiB. fsck --unreachable --no-reflogs now listed only the four earlier lab objects. Index contained the five main entries from Experiment 1, status clean on main.

Finding: creating a named reference restores reachability without recreating objects or checking out the snapshot. The recovered Commit, root Tree and detached.txt Blob are now reachable independently of reflogs.

## Conclusion

All five experiments support the distinction between immutable objects, mutable references, Index/Working Tree materialization, and reflog-based recovery. Preserve main, feature and recovered for subsequent labs.
