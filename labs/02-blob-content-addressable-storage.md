# Lab 02 — Blob and Content-Addressable Storage

**Status:** Experiments 1–4 verified; next: Index and shared Blob references.  
**Environment:** Apple Git 2.54.0, macOS, SHA-1 repository.  
**Sandbox:** `~/git-internals-lab`

## Questions to investigate

1. Can Git create a Blob without any Working Tree file, Index entry, or Commit?
2. Is a Blob ID the hash of raw file bytes, or of a typed and length-prefixed object representation?
3. Where does Git store loose objects, and how are their bytes encoded?
4. Does writing identical content twice create a second object?
5. What changes when we stage the same data using `git add`?

## Hypotheses

- H1: `git hash-object -w --stdin` creates an object without staging or committing.
- H2: SHA-1 is computed over `blob <size>\0<content>`, not merely the raw content.
- H3: A loose object is stored in a compressed file under `.git/objects/<first-two-hex>/<remaining-hex>`.
- H4: Equal typed content will yield the same OID and can be deduplicated.

## Experiment 1 — Create a Blob

User executed:

```console
% printf 'hello git\n' | git hash-object -w --stdin
8d0e41234f24b6da002d962a26c2495ea16a425f
```

The payload `hello git\n` is 10 bytes. A Git Blob's logical hash input is:

```text
blob 10\0hello git\n
```

Here, `\0` denotes one NUL byte and `\n` one newline byte.

Independent SHA-1 checks (not yet run on the user's Mac):

| Input | SHA-1 |
| --- | --- |
| Raw `hello git\n` | `d6a96ae3b442218a91512b9e1c57b9578b487a0b` |
| Git-encoded `blob 10\0hello git\n` | `8d0e41234f24b6da002d962a26c2495ea16a425f` |

**Finding:** H2 is supported by an independent exact hash match. Git returned an object ID after the write command; we have not yet inspected the local object file, index, or refs. Do not infer more from this single output.

## Next read-only inspection

```bash
oid=8d0e41234f24b6da002d962a26c2495ea16a425f
printf '\n=== Object type and size ===\n'
git cat-file -t "$oid"
git cat-file -s "$oid"
printf '\n=== Object payload ===\n'
git cat-file -p "$oid"
printf '\n=== Loose object file ===\n'
ls -l ".git/objects/${oid:0:2}/${oid:2}"
printf '\n=== Object count ===\n'
git count-objects -v
printf '\n=== Worktree and staging ===\n'
git status --short --branch
test -e .git/index && echo 'index present' || echo 'index absent'
printf '\n=== Branch ref ===\n'
test -e .git/refs/heads/main && echo 'main ref present' || echo 'main ref absent'
```

## Experiment 2 — On-disk inspection (verified 2026-12-01)

User-provided terminal evidence:

```text
$ git cat-file -t 8d0e41234f24b6da002d962a26c2495ea16a425f
blob
$ git cat-file -s 8d0e41234f24b6da002d962a26c2495ea16a425f
10
$ git cat-file -p 8d0e41234f24b6da002d962a26c2495ea16a425f
hello git
$ ls -l .git/objects/8d/0e41234f24b6da002d962a26c2495ea16a425f
-r--------  1 egonever  staff  26  1 Dec 17:19 .git/objects/8d/0e41234f24b6da002d962a26c2495ea16a425f
$ git count-objects -v
count: 1
size: 4
in-pack: 0
packs: 0
size-pack: 0
prune-packable: 0
garbage: 0
size-garbage: 0
$ git status --short --branch
## No commits yet on main
$ test -e .git/index && echo 'Index exists' || echo 'Index absent'
Index absent
$ test -e .git/refs/heads/main && echo 'main ref exists' || echo 'main ref absent'
main ref absent
```

## Verified findings

1. **H1 verified:** A Blob object was written and can be read even though the Index is absent and the branch remains unborn. The status output shows no working-tree files.
2. **H2 verified:** Git's object ID exactly matches the independent hash of the type/length-prefixed content.
3. **H3 partly verified:** The loose object exists under `.git/objects/8d/0e41234...` and is 26 bytes long. Its compressed byte representation has not yet been decompressed directly, so that part awaits Experiment 3.
4. **H4 pending:** Equal-content deduplication has not yet been tested by repeating the write.

**Size distinctions:** `git cat-file -s` reports a 10-byte payload. `ls -l` reports a 26-byte compressed on-disk file. `git count-objects -v` reports `size: 4` in KiB for storage-accounting purposes; this is not a logical object length.

**Reachability:** No existing branch ref or commit points to the Blob. Its presence in the database does not establish that it is reachable from a Git reference. It may eventually be garbage-collected subject to Git's retention rules.


## Notes

Git also supports SHA-256-format repositories; this lab deliberately uses SHA-1 for reproducibility.


## Experiment 3 — Independent raw byte decoding (verified 2026-12-01)

The user read the loose object with Python, decompressed it with `zlib`, and independently recomputed SHA-1 with `hashlib`.

Observed terminal output:

```text
=== Compressed object ===
Size: 26 bytes
Hex: 78014bcac94f52303460c848cdc9c95748cf2ce10200364105a3

=== Decompressed object ===
Size: 18 bytes
Representation: b'blob 10\x00hello git\n'
Hex: 626c6f622031300068656c6c6f206769740a

=== Independent SHA-1 verification ===
Computed: 8d0e41234f24b6da002d962a26c2495ea16a425f
Expected: 8d0e41234f24b6da002d962a26c2495ea16a425f
Match: True

=== Object components ===
Header: b'blob 10'
Payload: b'hello gi
```

The submitted log was truncated in its final payload line. The complete decoded representation and hex above independently establish the payload, so no missing output was inferred.

### Findings

- **H3 fully verified:** The 26-byte loose object is zlib-compressed and decompresses to exactly `blob 10\0hello git\n` (18 bytes).
- The hash is calculated over the decompressed typed representation, **not** the compressed file bytes.
- The representation encodes object type, payload length, NUL separator, and payload, so the payload can be recovered without Git.
- **H4 verified in Experiment 4:** Duplicate writes return the same object ID and leave one loose object file.


## Experiment 4 — Repeated insertion and deduplication (verified)

Actual terminal output:

```text
=== Before ===
count: 1
size: 4
in-pack: 0
packs: 0
size-pack: 0
prune-packable: 0
garbage: 0
size-garbage: 0

=== Write identical content twice ===
8d0e41234f24b6da002d962a26c2495ea16a425f
8d0e41234f24b6da002d962a26c2495ea16a425f

=== After ===
count: 1
size: 4
in-pack: 0
packs: 0
size-pack: 0
prune-packable: 0
garbage: 0
size-garbage: 0

=== Object files ===
.git/objects/8d/0e41234f24b6da002d962a26c2495ea16a425f
```

### Verified finding

Two additional writes of the exact same Blob return the existing SHA-1 OID. The loose-object count and allocated storage accounting remain unchanged, and there is still only one object file.

This establishes **persistent-storage deduplication for identical typed content** in this repository. It does not establish that Git performs no temporary writes internally.

### Next investigation

Create two differently named working-tree files with identical bytes, stage them, and inspect whether two Index entries can reference the same Blob OID. Observe the transition from an absent Index to a persisted Index without committing.
