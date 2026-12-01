# Lab 03 — Index and Staging

**Status:** Experiments 1–4 verified; Tree construction next.  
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


## Experiment 2 — Decode the binary Index (verified 2026-12-01)

The user executed a read-only Python decoder against the actual `.git/index` file. The script parsed the 12-byte header, two entries, and trailing checksum.

### Actual terminal output

```text
=== Index header ===
Signature: b'DIRC'
Version: 2
Entry count: 2
Total bytes: 176

=== Index entries ===
Entry 1:
  Path: a.txt
  OID: 8d0e41234f24b6da002d962a26c2495ea16a425f
  Mode: 0o100644
  Stage: 0
  Entry bytes: 72
Entry 2:
  Path: b.txt
  OID: 8d0e41234f24b6da002d962a26c2495ea16a425f
  Mode: 0o100644
  Stage: 0
  Entry bytes: 72

=== Checksum ===
Stored: fa5b373e2db3009916d71a5674218f670f5a68d7
Computed: fa5b373e2db3009916d71a5674218f670f5a68d7
Match: True
Entries end at offset: 156
Checksum begins at: 156
```

### Verified findings

1. The Index uses the `DIRC` signature and version **2** in this repository.
2. The header reports **two entries**, each encoding a distinct file path but referencing the same Blob OID.
3. Each entry occupies 72 bytes: 40 bytes stat data, 20 bytes SHA-1 OID, 2 bytes flags, and 10 bytes for a NUL-terminated five-byte pathname plus padding.
4. The 176-byte file layout is **12-byte header + 72-byte entry + 72-byte entry + 20-byte checksum**. Entries finish at offset 156, exactly where the checksum starts.
5. SHA-1 over all bytes before the trailer exactly matches the 20-byte stored checksum.
6. The two paths appear in alphabetical order. This observation is consistent with the index-format sorting rule, but this two-entry test alone cannot establish that rule universally.

### Remaining questions

- What stat metadata values are stored, and how are they used by `git status`?
- How does changing a file *without staging* affect Working Tree, Index, and Blob objects?
- How does a staged modification change the Index entry's OID?
- How does `git write-tree` convert the flat Index into immutable Tree objects?



## Experiment 3 — Working Tree modification without staging (verified 2026-12-01)

Command sequence:

```bash
printf 'hello git modified\n' > a.txt
cat a.txt
cat b.txt
git ls-files --stage
git status --short
git diff -- a.txt
git diff --cached -- a.txt
git count-objects -v
```

Actual observed output:

```text
=== Working Tree contents ===
hello git modified
hello git

=== Index entries ===
100644 8d0e41234f24b6da002d962a26c2495ea16a425f 0	a.txt
100644 8d0e41234f24b6da002d962a26c2495ea16a425f 0	b.txt

=== Git status ===
AM a.txt
A  b.txt

=== Unstaged diff ===
diff --git a/a.txt b/a.txt
index 8d0e412..8f14ffa 100644
--- a/a.txt
+++ b/a.txt
@@ -1 +1 @@
-hello git
+hello git modified

=== Staged diff ===
diff --git a/a.txt b/a.txt
new file mode 100644
index 0000000..8d0e412
--- /dev/null
+++ b/a.txt
@@ -0,0 +1 @@
+hello git

=== Object count ===
count: 1
size: 4
in-pack: 0
packs: 0
size-pack: 0
prune-packable: 0
garbage: 0
size-garbage: 0
```

### Verified findings

- **Working Tree changed:** `a.txt` now contains `hello git modified\n`, while `b.txt` remains unchanged.
- **Index unchanged:** Both entries still reference `8d0e412...`. The status `AM a.txt` reports a staged addition plus unstaged modification.
- **Object database unchanged:** Loose-object count remains 1; computing a would-be content OID for a diff does not require persistently storing a new Blob.
- **Diff semantics established:** `git diff` reports Index vs Working Tree; `git diff --cached` reports Index vs HEAD. Because HEAD is unborn, the cached diff shows a new file relative to an empty snapshot.
- **New hash observed:** `8f14ffa` is the abbreviated Object ID representing the modified Working Tree version shown by the diff, not evidence that this object is already stored.

### Next experiment

Stage only `a.txt` and inspect whether its Index OID changes while `b.txt` continues referencing `8d0e412...`, and whether the object count increases to two.


## Experiment 4 — Stage modified file (verified 2026-12-01)

Command executed: `git add a.txt`, followed by Index, object count, status and diff inspections.

Actual evidence:

```text
=== Index entries ===
100644 8f14ffa56a7df40928634c7f467c952d7900c83f 0	a.txt
100644 8d0e41234f24b6da002d962a26c2495ea16a425f 0	b.txt

=== Object database ===
count: 2
size: 8
in-pack: 0
packs: 0

=== Git status ===
## No commits yet on main
A  a.txt
A  b.txt

=== Unstaged diff ===
[empty]

=== Staged diff ===
diff --git a/a.txt b/a.txt
new file mode 100644
index 0000000..8f14ffa
--- /dev/null
+++ b/a.txt
@@ -0,0 +1 @@
+hello git modified

=== Object types ===
blob
Blob
```

### Verified findings

- **H1:** A second Blob was created. Both object-type queries returned `blob` (the second was capitalized in the user's copied output as `Blob`; object ID and count corroborate the interpretation).
- **H2:** `a.txt` now references `8f14ffa56a7df40928634c7f467c952d7900c83f`.
- **H3:** `b.txt` still references `8d0e41234f24b6da002d962a26c2495ea16a425f`.
- **H4:** Loose-object count increased from 1 to 2; `size` from 4 to 8 KiB.
- **H5:** `main` remains unborn; no Commit yet. Given only two Blob objects, no Tree object was created in this experiment.
- Unstaged diff became empty; cached diff reflects the staged content as a newly added file against the unborn HEAD.

## Next experiment — Turn Index into Tree

Investigate `git write-tree`: predict the root Tree OID, examine the Tree entries, count the new objects, and confirm no Commit or branch ref is created.
