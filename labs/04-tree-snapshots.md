# Lab 04 — Tree Objects and Snapshot Construction

**Status:** Experiment 1 verified; further binary and sharing tests pending.  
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
