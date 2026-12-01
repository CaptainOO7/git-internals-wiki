# Lab 03 — Index and Staging

**Status:** Experiment 1 verified; binary format inspection pending.  
**Environment:** Apple Git 2.54.0, macOS, SHA-1 object format.

## Questions

1. Can differently named files refer to exactly the same Blob OID?
2. How many Index entries will Git create for those two files?
3. Does staging create a commit?
4. When does `.git/index` first appear?
5. How are the Index header, sorted entries, stat information, paths, and checksum encoded on disk?

## Hypotheses for Experiment 1

- H1: Different file paths can share a Blob ID.
- H2: The Index retains a separate entry per staged file path.
- H3: `git add` creates the Index without producing a Commit.

## Experiment 1 — Two files, one Blob (verified 2026-12-01)

Commands executed:

```bash
printf 'hello git\n' > a.txt
printf 'hello git\n' > b.txt
git status --short
git count-objects -v
git add a.txt b.txt
git ls-files --stage
ls -lh .git/index
git count-objects -v
git status --short --branch
```

Actual output (selected):

```text
=== Before git add ===
?? a.txt
?? b.txt
count: 1
size: 4

=== Index entries ===
100644 8d0e41234f24b6da002d962a26c2495ea16a425f 0	a.txt
100644 8d0e41234f24b6da002d962a26c2495ea16a425f 0	b.txt

=== Index file ===
-rw-------  1 egonever  staff   176B  1 Dec 18:01 .git/index

=== Object database ===
count: 1
size: 4
in-pack: 0
packs: 0

=== Branch status ===
## No commits yet on main
A  a.txt
A  b.txt
```

### Verified findings

- **H1 confirmed:** Different path names share the exact same Blob OID.
- **H2 confirmed:** The Index contains two separate stage-0 entries referencing that OID.
- **H3 confirmed:** The Index exists (176 bytes), but the branch remains unborn and no commit was created.
- `git add` did not increase the existing loose-object count of one, because the Blob already existed.
- `git status` indicates both paths are staged additions.

### Binary format hypothesis (not yet verified)

The size of 176 bytes is consistent with Index v2, assuming a 12-byte header, two 72-byte entries (each including the short NUL-terminated path and 8-byte alignment), and a 20-byte SHA-1 trailer: `12 + 72 + 72 + 20 = 176`.

The version and entry layout must be checked against the actual binary bytes; size alone does not establish the file format.

## Experiment 2 — Inspect Index binary representation

Pending user execution and evidence. Check `DIRC` signature, version, count, entry lengths, paths, OIDs and trailing SHA-1.
