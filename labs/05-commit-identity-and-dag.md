# Lab 05 — Commit Identity and DAG

**Status:** Experiments 1–6 verified; divergent Commit DAG established.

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


## Experiment 2 — Object inventory (verified 2026-12-05)

User reports that the extra objects resulted from testing their Git watcher.

### Observed object inventory

```text
0191870848c0a95dd27965b3c445263b949d3ef8 commit 195
25f8d456418b555cb9ee864a8ebbfd908b96e3ee blob 16
2c1b97610a5a69e0a0d8ac5c31613668580de23c blob 5
2db6464748c63e4c37e7bdf555db61fc528857f0 tree 127
3b0086f91c1a7ada05abf5a09e044c59b8be890f blob 4
3c85273ac17a0dac3c955cfabe15cdbe960e1c48 tree 127
45b983be36b73c0788dc9cbcb76cbb80fc7bb057 blob 3
55fae2627cbdd7242be17cb70dc597f3a6d393af tree 35
5626abf0f72e58d7a153368ba57db4c673c0e171 blob 4
5c1ca5a8a11633f36994d47f8902c9f4322de773 tree 37
5ccbbfabaa39c27d1d97ebf784fc1ee74c9515cf blob 25
628cf868ba9a722a16ebe077c400e05743ad946a blob 19
6ebd67f05cb4f76ec4b496e157e8358cb2d7a3e5 tree 35
71ec4bb568a700001aa2671da09d374180c5c8db blob 22
730b79ad0493ae54dcc3589ca6c0ff4951cb5bc4 tree 66
8d0e41234f24b6da002d962a26c2495ea16a425f blob 10
8f14ffa56a7df40928634c7f467c952d7900c83f blob 19
9af407fc42ea9ecff4ff4ef8590abe1b6e5659b0 blob 22
a86ffb303d0dc3bafc572bb0d163a4afaae8d451 blob 22
b2cde1851fb7895abe2b793cbb71947c01e5c7fd blob 6
bb27dc8efe9930d324956606ddd355a832183cd3 blob 22
c5acf24b3c00fcc2066cc29e25a6b9a2e1d46eba blob 19
f719efd430d52bcfc8566a43b2eb655688d38871 blob 4

=== Commit history ===
* 0191870 (HEAD -> main) Initial snapshot

=== Reflog ===
0191870 (HEAD -> main) refs/heads/main@{0}: commit (initial): Initial snapshot
0191870 (HEAD -> main) HEAD@{0}: commit (initial): Initial snapshot

=== HEAD snapshot ===
100644 blob 8f14ffa56a7df40928634c7f467c952d7900c83f a.txt
100644 blob 8d0e41234f24b6da002d962a26c2495ea16a425f b.txt
100644 blob 25f8d456418b555cb9ee864a8ebbfd908b96e3ee docs/README.md
100644 blob 628cf868ba9a722a16ebe077c400e05743ad946a src/main.py

=== Object count ===
count: 23
size: 92
in-pack: 0
packs: 0
```

### Accounting

- Original experiments produced **5 Blobs and 6 Trees** (11 objects).
- The initial Commit added one known Commit object `0191870848c0a95dd27965b3c445263b949d3ef8`.
- The inventory contains **11 additional Blobs** not present in the known experiment baseline. The user identifies these as watcher-test artifacts.
- **Do not delete all unreachable objects:** earlier Tree and Blob snapshots were intentionally created for the lab and should be preserved.
- Proposed safe cleanup: only the eleven explicitly inventoried candidate Blob IDs, after checking they are loose, have type `blob`, and are not referenced by Git refs, reflogs, or the Index. No deletion has been executed in this chat.


## Experiment 2 — Targeted object cleanup completed (verified from user terminal output)

After the first cleanup script had verified candidates but failed to read interactive input from a Python heredoc (EOFError, no deletions), the user ran a corrected noninteractive script that revalidated and deleted exactly the 11 previously identified loose watcher-test Blob files.

### Actual output

```text
Verified 11 safe cleanup candidates.
Deleted: 1b97610a5a69e0a0d8ac5c31613668580de23c
Deleted: 0086f91c1a7ada05abf5a09e044c59b8be890f
Deleted: b983be36b73c0788dc9cbcb76cbb80fc7bb057
Deleted: 26abf0f72e58d7a153368ba57db4c673c0e171
Deleted: cbbfabaa39c27d1d97ebf784fc1ee74c9515cf
Deleted: ec4bb568a700001aa2671da09d374180c5c8db
Deleted: f407fc42ea9ecff4ff4ef8590abe1b6e5659b0
Deleted: 6ffb303d0dc3bafc572bb0d163a4afaae8d451
Deleted: cde1851fb7895abe2b793cbb71947c01e5c7fd
Deleted: 27dc8efe9930d324956606ddd355a832183cd3
Deleted: 19efd430d52bcfc8566a43b2eb655688d38871

=== Remaining object statistics ===
count: 12
size: 48
in-pack: 0
packs: 0
size-pack: 0
prune-packable: 0
garbage: 0
size-garbage: 0

=== Repository integrity ===
Checking ref database: 100% (1/1), done.
dangling tree 2db6464748c63e4c37e7bdf555db61fc528857f0
dangling tree 730b79ad0493ae54dcc3589ca6c0ff4951cb5bc4
```

### Findings

- The 11 explicitly identified watcher-test Blobs were deleted after revalidating their types, loose-file existence, and absence from referenced objects and Index entries.
- Object count returned from **23** to **12**, and storage accounting from **92 KiB** to **48 KiB**.
- The connectivity check reported no missing objects or broken references.
- The two dangling Trees are intentional products of earlier `git write-tree` experiments, with IDs `2db6464748c63e4c37e7bdf555db61fc528857f0` and `730b79ad0493ae54dcc3589ca6c0ff4951cb5bc4`. Preserve these as lab evidence. Dangling/unreachable objects are subject to future garbage collection unless retained by a reference.
- The only Commit remains the initial Commit `0191870848c0a95dd27965b3c445263b949d3ef8`, referencing root Tree `3c85273ac17a0dac3c955cfabe15cdbe960e1c48`.

### Next: Independently decode and hash the Commit

Read and zlib-decompress the loose Commit, validate its typed header and payload length, parse the `tree`, `author`, and `committer` fields, and compare SHA-1 to the Commit OID without rewriting the repository.


## Experiment 3 — Decode the first Commit (verified 2026-12-05)

The user independently read and decompressed the loose Commit with Python's `zlib`, parsed the header and fields, and recomputed SHA-1 with `hashlib`.

### Actual output

```text
=== Commit object encoding ===
Compressed bytes: 140
Uncompressed bytes: 206
Header: b'commit 195'
Payload length: 195

=== Commit payload ===
tree 3c85273ac17a0dac3c955cfabe15cdbe960e1c48
author Git Internals Lab <lab@example.invalid> 1796440069 +0800
committer Git Internals Lab <lab@example.invalid> 1796440069 +0800

Initial snapshot

=== Parsed headers ===
b'tree 3c85273ac17a0dac3c955cfabe15cdbe960e1c48'
b'author Git Internals Lab <lab@example.invalid> 1796440069 +0800'
b'committer Git Internals Lab <lab@example.invalid> 1796440069 +0800'

=== Parent references ===
Parent count: 0

=== Independent SHA-1 verification ===
Computed: 0191870848c0a95dd27965b3c445263b949d3ef8
Expected: 0191870848c0a95dd27965b3c445263b949d3ef8
Match: True

=== Header size validation ===
Declared: 195
Actual: 195
Match: True
```

### Verified findings

- Loose file size: 140 compressed bytes, decompressing to 206 bytes.
- The full encoding is an 11-byte `commit 195\0` header followed by a 195-byte payload.
- The root Commit has exactly zero `parent` headers.
- The Tree field refers to the pre-existing root snapshot `3c85273ac17a0dac3c955cfabe15cdbe960e1c48`.
- Author and committer both identify `Git Internals Lab <lab@example.invalid>` at Unix timestamp `1796440069` with offset `+0800`.
- Independent SHA-1 of the decompressed bytes matches the stored Commit OID exactly.

### Next experiment

Create a second commit with one controlled file change. Verify one `parent` entry referencing root Commit `0191870848c0a95dd27965b3c445263b949d3ef8`, observe HEAD/branch movement, and compare Tree references.


## Experiment 4 — Second Commit and parent link (verified 2026-12-05)

The user changed only `src/main.py` to `print("version 3")`, staged it, and created a second Commit. Their terminal screen was cleared, so the evidence below was reconstructed from read-only Git commands.

### Actual observed evidence

```text
=== Commit graph ===
* 1a901c6 (HEAD -> main) Update main.py to version 3
* 0191870 Initial snapshot

=== HEAD Commit ===
tree a60cf460a14986b8ebbc25d7724da57a4601421e
parent 0191870848c0a95dd27965b3c445263b949d3ef8
author Git Internals Lab <lab@example.invalid> 1796441715 +0800
committer Git Internals Lab <lab@example.invalid> 1796441715 +0800

Update main.py to version 3

=== Parent Commit ===
0191870848c0a95dd27965b3c445263b949d3ef8

=== Root Trees ===
a60cf460a14986b8ebbc25d7724da57a4601421e
3c85273ac17a0dac3c955cfabe15cdbe960e1c48

=== Changed objects ===
M	src/main.py

=== Object database ===
count: 16
size: 64
in-pack: 0
packs: 0
size-pack: 0
prune-packable: 0
garbage: 0
size-garbage: 0

=== Repository status ===
## main
```

### Findings

- A second Commit exists at `main` (abbreviated `1a901c6`) and contains exactly one `parent` line identifying root Commit `0191870848c0a95dd27965b3c445263b949d3ef8`.
- The root Tree changed from `3c85273ac17a0dac3c955cfabe15cdbe960e1c48` to `a60cf460a14986b8ebbc25d7724da57a4601421e`.
- `git diff-tree` lists only `src/main.py` as changed.
- Loose object count increased from 12 to 16, consistent with 1 Blob + 2 Trees + 1 Commit; the new Blob and child Tree identities have not yet been directly inspected.
- `HEAD` resolves to the new tip; `main` advances, while the root Commit remains in the graph.
- `git status --short --branch` prints only `## main`, indicating a clean state. Previously untracked `git-watch.py` was not reported; the reason has not been investigated.

### Next experiment

Create a feature branch from the current tip, make separate commits on feature and main, and inspect branch refs and divergent commit-parent relationships. Before that, optional read-only confirmation of the new child Tree and Blob IDs via `git ls-tree -r HEAD` and `git ls-tree HEAD:src`.


## Experiment 5 — Lightweight branch creation (verified 2026-12-05)

The user executed `git switch -c feature` at Commit `1a901c63a8384c2cad0c0cea599b61f869166b98`, then inspected HEAD, branch references, object counts, and the Commit graph.

### Actual evidence

```text
=== Before branch creation ===
* main 1a901c6 Update main.py to version 3
count: 16
size: 64
in-pack: 0
packs: 0

=== Create and switch to feature ===
Switched to a new branch 'feature'

=== HEAD ===
ref: refs/heads/feature
refs/heads/feature

=== Branch references ===
1a901c63a8384c2cad0c0cea599b61f869166b98 refs/heads/feature
1a901c63a8384c2cad0c0cea599b61f869166b98 refs/heads/main

=== Resolve both branches ===
1a901c63a8384c2cad0c0cea599b61f869166b98
1a901c63a8384c2cad0c0cea599b61f869166b98

=== Object database ===
count: 16
size: 64
in-pack: 0
packs: 0

=== Commit graph ===
* 1a901c6 (HEAD -> feature, main) Update main.py to version 3
* 0191870 Initial snapshot
```

### Verified findings

1. `git switch -c feature` created a new named branch reference pointing at the same Commit as `main`.
2. `HEAD` is a symbolic ref to `refs/heads/feature`.
3. Both branches resolve to the exact OID `1a901c63a8384c2cad0c0cea599b61f869166b98`.
4. Loose object count and storage accounting are unchanged at 16 and 64 KiB, respectively. No new Blob, Tree, or Commit object was created.
5. Both branch tips currently share the same existing two-Commit history.
6. This does not imply Git made zero filesystem changes; the branch ref and symbolic HEAD were updated.

### Next experiment

Create one Commit exclusively on `feature`, then a separate Commit on `main`; verify the shared parent and divergent tips using `git log --all --graph`, `git merge-base`, and `git cat-file -p`.


## Experiment 6 — Divergent Commit DAG (verified 2026-12-05)

Actual user evidence:

```text
=== Current branch ===
feature

=== Commit on feature ===
[feature 8873a46] Add feature implementation
 1 file changed, 1 insertion(+)
 create mode 100644 feature.txt

=== Switch to main ===
Switched to branch 'main'

=== Commit on main ===
[main 6652915] Add mainline update
 1 file changed, 1 insertion(+)
 create mode 100644 mainline.txt

=== Complete Commit DAG ===
* 8873a46 (feature) Add feature implementation
| * 6652915 (HEAD -> main) Add mainline update
|/
* 1a901c6 Update main.py to version 3
* 0191870 Initial snapshot

=== Branch tips ===
8873a461e90d8c116e0e8276d6acc9bce1144648 refs/heads/feature
6652915db7c886b009c26819f23ec87772c33354 refs/heads/main

=== Common ancestor ===
1a901c63a8384c2cad0c0cea599b61f869166b98

=== Parent of feature tip ===
1a901c63a8384c2cad0c0cea599b61f869166b98

=== Parent of main tip ===
1a901c63a8384c2cad0c0cea599b61f869166b98

=== Object database ===
count: 22
size: 88
in-pack: 0
packs: 0
size-pack: 0
prune-packable: 0
garbage: 0
size-garbage: 0

=== Working Tree status ===
## main
```

### Verified findings

- Both new commits have the exact same parent, and branch references advance independently.
- The common ancestor returned by `git merge-base main feature` is the shared parent.
- The graph has four commits with divergent tips; the original two commits remain in history.
- Loose objects increased from 16 to 22, consistent with two Blobs, two root Trees and two Commits. Individual new Blob and Tree IDs have not yet been inventoried.
- Current branch is main and status is clean.

### Next investigation

Before merging or rewriting history, inspect branch switching and detached HEAD to distinguish changes to symbolic references, Index and Working Tree from object allocation. Preserve both divergent branch tips for later merge and rebase experiments.
