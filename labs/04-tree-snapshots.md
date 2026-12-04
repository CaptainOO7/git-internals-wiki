# Lab 04 — Tree Objects and Snapshot Construction

**Status:** Experiments 1–4 verified; structural sharing confirmed.  
**Environment:** Apple Git 2.54.0 (macOS), SHA-1 repository.

## Questions to investigate

1. Can Git construct a persistent Tree without creating a Commit?
2. Does the Tree reference existing Blob objects without copying their contents?
3. Does `git write-tree` alter the Index?
4. What exact binary representation produces the Tree object ID?
5. Can repeated `git write-tree` calls reuse an existing Tree?
6. How do nested directories lead to multiple Tree objects and structural sharing?

## Hypotheses (Experiment 1)

- H1: `git write-tree` builds a Tree from the Index.
- H2: That Tree references the existing Blobs, without duplicating them.
- H3: Object count increases from 2 to 3.
- H4: The branch remains unborn, and no Commit exists.
- H5: Index entries remain unchanged.

## Experiment 1 — Construct the first Tree (verified 2026-12-01)

Command:

```bash
tree_oid=$(git write-tree)
git cat-file -t "$tree_oid"
git cat-file -p "$tree_oid"
git count-objects -v
git ls-files --stage
git status --short --branch
```

Observed terminal output:

```text
=== Create Tree from Index ===
Tree OID: 730b79ad0493ae54dcc3589ca6c0ff4951cb5bc4

=== Object type ===
tree

=== Tree contents ===
100644 blob 8f14ffa56a7df40928634c7f467c952d7900c83f	a.txt
100644 blob 8d0e41234f24b6da002d962a26c2495ea16a425f	b.txt

=== Object database ===
count: 3
size: 12
in-pack: 0
packs: 0
size-pack: 0
prune-packable: 0
garbage: 0
size-garbage: 0

=== Index entries ===
100644 8f14ffa56a7df40928634c7f467c952d7900c83f 0	a.txt
100644 8d0e41234f24b6da002d962a26c2495ea16a425f 0	b.txt

=== Branch status ===
## No commits yet on main
A  a.txt
A  b.txt
```

## Verified findings

1. **H1:** `git write-tree` returned a valid Tree OID, confirmed by `git cat-file -t`.
2. **H2:** The Tree references precisely the two pre-existing Blob IDs; the object count increases by only one.
3. **H3:** Total loose objects increased from 2 to 3, with no packfiles.
4. **H4:** `main` remains unborn and the database contains only the two known Blobs and the new Tree, not a Commit.
5. **H5:** Index path-to-OID entries remain unchanged. The test did not compare every binary Index byte; optional metadata/extensions may be refreshed by Git commands.

## Interpretation

A Tree is an immutable, content-addressed directory snapshot. It does not contain author, commit message, parent history or branch information. The snapshot can exist without any Commit referencing it. It is currently unreachable from branch history.

## Next experiments

- Independently decompress and parse the Tree's binary representation, noting that Tree entries store **binary** OIDs and no per-entry stat cache.
- Repeat `git write-tree` to test stable content-addressed identity.
- Introduce nested directories and modify one subtree to observe structural sharing.


## Experiment 2 — Independent Tree binary decoding (verified 2026-12-02)

The user decompressed the loose Tree object using Python `zlib`, parsed the entries from the raw binary payload, and independently calculated SHA-1.

### Actual evidence

```text
=== Tree header ===
Header: b'tree 66'
Payload bytes: 66

=== Tree entries ===
a.txt: mode=100644, oid=8f14ffa56a7df40928634c7f467c952d7900c83f
b.txt: mode=100644, oid=8d0e41234f24b6da002d962a26c2495ea16a425f

Entry count: 2

=== SHA-1 verification ===
Computed: 730b79ad0493ae54dcc3589ca6c0ff4951cb5bc4
Expected: 730b79ad0493ae54dcc3589ca6c0ff4951cb5bc4
Match: True

=== Raw payload ===
b'100644 a.txt\x00\x8f\x14\xff\xa5j}\xf4\t(cL\x7fF|\x95-y\x00\xc8?100644 b.txt\x00\x8d\x0eA#O$\xb6\xda\x00-\x96*&\xc2I^\xa1jB_'
```

### Verified findings

1. The uncompressed Tree header is `tree 66`, so the payload contains exactly 66 bytes.
2. There are two entries; each has the 6-byte mode `100644`, one separating space, a five-byte name, one NUL byte, and a 20-byte binary object ID: **33 bytes per entry**.
3. The uncompressed whole object is **74 bytes**: `tree 66` (7), NUL (1), payload (66).
4. The independently computed SHA-1 exactly matches the expected Tree OID `730b79ad0493ae54dcc3589ca6c0ff4951cb5bc4`.
5. The decoded entries have modes, filenames, and OIDs but no file timestamps, inode IDs or stat-cache fields. (The observed Tree entries are plain Blob references.)
6. The Tree stores entry object IDs as **binary** 20-byte values rather than the 40-character hexadecimal display form.

### Comparison with Index v2

The same two files occupied **176 bytes** in the serialized Index v2, compared with **74 uncompressed bytes** for the Tree object. Unlike Tree entries, Index entries retain stat metadata and conflict-stage flags, and use 8-byte alignment.

### Next investigation

Test whether repeated `git write-tree` reuses the identical immutable root Tree, then create nested directories and observe how subtrees are referenced and shared.


## Experiment 3 — Nested directory Tree creation (partially verified 2026-12-03)

User staged `src/main.py` and `docs/README.md` and ran `git write-tree`.

### Actual observed evidence

```text
=== Index entries ===
100644 8f14ffa56a7df40928634c7f467c952d7900c83f 0	a.txt
100644 8d0e41234f24b6da002d962a26c2495ea16a425f 0	b.txt
100644 25f8d456418b555cb9ee864a8ebbfd908b96e3ee 0	docs/README.md
100644 c5acf24b3c00fcc2066cc29e25a6b9a2e1d46eba 0	src/main.py

=== Construct Tree ===
Root Tree v1: 2db6464748c63e4c37e7bdf555db61fc528857f0

=== Tree hierarchy ===
100644 blob 8f14ffa56a7df40928634c7f467c952d7900c83f	a.txt
100644 blob 8d0e41234f24b6da002d962a26c2495ea16a425f	b.txt
040000 tree 5c1ca5a8a11633f36994d47f8902c9f4322de773	docs
040000 tree 6ebd67f05cb4f76ec4b496e157e8358cb2d7a3e5	src

=== src subtree ===
zsh: bad substitution
```

### Verified findings

- The root Tree points to existing Blobs for `a.txt`, `b.txt`, and new child Trees for `docs` and `src`.
- The two new files were staged and their Blob IDs recorded.
- The command `git ls-tree "$tree_v1:src"` failed in zsh because the colon was interpreted in parameter expansion. Use `git ls-tree "${tree_v1}:src"`, or the literal root Tree ID.
- Subtree contents, final object count, and repeated-write deduplication have **not yet** been independently inspected in this experiment.

### Next command

```bash
root=2db6464748c63e4c37e7bdf555db61fc528857f0
git ls-tree "${root}:src"
git ls-tree "${root}:docs"
git count-objects -v
```

Next: modify only `src/main.py`, stage, write a new root Tree, and compare `src` and `docs` subtree IDs.


## Experiment 3 — Nested baseline completed (verified from user output)

Follow-up inspection succeeded:

```text
=== src subtree ===
100644 blob c5acf24b3c00fcc2066cc29e25a6b9a2e1d46eba	main.py

=== docs subtree ===
100644 blob 25f8d456418b555cb9ee864a8ebbfd908b96e3ee	README.md

=== Object count ===
count: 8
size: 32
in-pack: 0
packs: 0
size-pack: 0
prune-packable: 0
garbage: 0
size-garbage: 0

=== Repeat git write-tree ===
2db6464748c63e4c37e7bdf555db61fc528857f0
```

### Verified findings

- The `src` Tree references exactly the observed `main.py` Blob and the `docs` Tree references the observed `README.md` Blob.
- The eight loose objects are accountable as **4 Blobs and 4 Trees**: `8d0e412`, `8f14ffa`, `25f8d456`, `c5acf24b` (Blobs) and `730b79ad`, `5c1ca5a8`, `6ebd67f0`, `2db64647` (Trees).
- Repeating `git write-tree` on the unchanged Index returned the identical root ID. The count of eight was measured *before* the repeated write; a post-repeat count is still needed to independently verify that no additional physical object appeared.
- This establishes stable content addressing for the complete Tree, but **cross-snapshot structural sharing** (unchanged subtree referenced by different root snapshots) remains to be tested.

### Next: Change one subtree

Modify and stage only `src/main.py`, construct a new root Tree, and compare IDs of `src`, `docs`, and the root against this baseline.


## Experiment 4 — Structural sharing between two root snapshots (verified 2026-12-04)

Changed only `src/main.py` from version 1 to version 2, staged that path, and built a new root Tree.

### Actual user evidence

```text
=== Create new root Tree ===
Root v2: 3c85273ac17a0dac3c955cfabe15cdbe960e1c48

=== Compare root Trees ===
100644 blob 8f14ffa56a7df40928634c7f467c952d7900c83f a.txt
100644 blob 8d0e41234f24b6da002d962a26c2495ea16a425f b.txt
040000 tree 5c1ca5a8a11633f36994d47f8902c9f4322de773 docs
040000 tree 6ebd67f05cb4f76ec4b496e157e8358cb2d7a3e5 src
100644 blob 8f14ffa56a7df40928634c7f467c952d7900c83f a.txt
100644 blob 8d0e41234f24b6da002d962a26c2495ea16a425f b.txt
040000 tree 5c1ca5a8a11633f36994d47f8902c9f4322de773 docs
040000 tree 55fae2627cbdd7242be17cb70dc597f3a6d393af src

=== Compare src subtrees ===
100644 blob c5acf24b3c00fcc2066cc29e25a6b9a2e1d46eba main.py
100644 blob 628cf868ba9a722a16ebe077c400e05743ad946a main.py

=== Compare docs subtrees ===
100644 blob 25f8d456418b555cb9ee864a8ebbfd908b96e3ee README.md
100644 blob 25f8d456418b555cb9ee864a8ebbfd908b96e3ee README.md

=== Object counts ===
count: 11
size: 44
in-pack: 0
packs: 0
size-pack: 0
prune-packable: 0
garbage: 0
size-garbage: 0
```

### Verified findings

1. Root Tree changed from `2db6464748c63e4c37e7bdf555db61fc528857f0` to `3c85273ac17a0dac3c955cfabe15cdbe960e1c48`.
2. Changed `src/main.py` produced Blob `628cf868ba9a722a16ebe077c400e05743ad946a` instead of `c5acf24b3c00fcc2066cc29e25a6b9a2e1d46eba`.
3. Its ancestor `src/` Tree changed from `6ebd67f05cb4f76ec4b496e157e8358cb2d7a3e5` to `55fae2627cbdd7242be17cb70dc597f3a6d393af`.
4. The unrelated `docs/` Tree remained exactly `5c1ca5a8a11633f36994d47f8902c9f4322de773`; the README Blob also retained `25f8d456418b555cb9ee864a8ebbfd908b96e3ee`.
5. Root-level `a.txt` and `b.txt` retained their Blob IDs.
6. Object count increased from **8 to 11**: exactly one new Blob and two new Trees. No packfiles exist.

### Architectural conclusion

Git's snapshots use immutable objects and **structural sharing**: a change to one leaf causes new objects along its ancestor path, while unrelated subtrees are referenced unchanged by different root Trees. The experiment proves logical object reuse; Packfile and delta compression are separate physical storage topics.

### Next lab

**Lab 05 — Commit identity and parent DAG.** Convert the current staged snapshot into the first Commit, then inspect the Commit object's `tree`, author, committer and message, and the transition from unborn `main` to a branch referencing that Commit.
