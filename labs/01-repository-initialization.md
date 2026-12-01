# Lab 01 — Repository Initialization

**Status:** Experiments 1 and 2 verified; first-object experiment pending  
**Environment:** macOS, zsh, Apple Git 2.54.0 (`/usr/bin/git`)  
**Sandbox:** `~/git-internals-lab` (confirmed empty before initialization)

## Objective

Discover what `git init` actually creates, and distinguish Git's object database, refs, HEAD, and Index before the first commit.

## Questions to investigate

1. Does a newly initialized repository contain any Git objects?
2. Does the `main` branch exist before the first commit, or is it merely an unborn branch?
3. What does `HEAD` contain before any commits?
4. Does `.git/index` exist immediately after initialization?
5. What is the minimum on-disk state required to represent an empty repository?
6. Which paths are files, which are directories, and which may vary with Git versions or configuration?
7. How do `git symbolic-ref HEAD`, `git show-ref`, and `git rev-parse --verify HEAD` behave before the first commit?

## Hypotheses (not verified)

- H1: Initializing a repository does not require creating any commit, tree, or blob objects.
- H2: `HEAD` is initially a symbolic reference to the configured default branch, but the target branch reference may not exist yet.
- H3: The Index may not be present until Git first needs to write staging state.
- H4: Git can represent an initialized yet commit-less repository using metadata and references without a commit graph.

## Experiment plan

### Baseline: already observed

```text
git version 2.54.0 (Apple Git-157)
/usr/bin/git
/Users/egonever/git-internals-lab
total 0
```

### Step 1 — Initialize with a deterministic branch and object format

Run from the empty sandbox:

```bash
cd ~/git-internals-lab
git init --object-format=sha1 --initial-branch=main
```

### Step 2 — Inspect the initial internal state

```bash
printf '\n--- .git entries ---\n'
find .git -maxdepth 3 -print | sort
printf '\n--- HEAD contents ---\n'
cat .git/HEAD
printf '\n--- symbolic HEAD ---\n'
git symbolic-ref HEAD
printf '\n--- refs ---\n'
git show-ref || true
printf '\n--- resolved HEAD ---\n'
git rev-parse --verify HEAD || true
printf '\n--- index existence ---\n'
test -e .git/index && echo present || echo absent
printf '\n--- object count ---\n'
git count-objects -v
printf '\n--- object format ---\n'
git rev-parse --show-object-format
```

## Evidence — Experiment 1 (2026-12-01)

The user ran `git init --object-format=sha1 --initial-branch=main`, which reported successful initialization in `/Users/egonever/git-internals-lab/.git/`.

Selected read-only inspection results:

```text
.git/HEAD: ref: refs/heads/main
git symbolic-ref HEAD: refs/heads/main
refs/heads/main does not exist
.git/index does not exist
git count-objects -v:
count: 0
size: 0
in-pack: 0
packs: 0
size-pack: 0
prune-packable: 0
garbage: 0
size-garbage: 0
git rev-parse --show-object-format: sha1
```

The directory listing shows `.git/config`, `.git/description`, `.git/HEAD`, sample hooks, `.git/info/exclude`, empty `.git/objects/{info,pack}` directories and `.git/refs/{heads,tags}` directories. No Index file or branch-ref file was present.

## Verified findings

1. **H1 supported:** The repository initialized with no loose objects or packfiles (`count: 0`, `in-pack: 0`, `packs: 0`).
2. **H2 supported:** `HEAD` is a symbolic reference to `refs/heads/main`; the target branch file does not yet exist. This is the **unborn branch** state.
3. **H3 supported:** `.git/index` is absent after initialization. This does not imply that Git never uses an Index for an empty repository, just that this initial state has not persisted one.
4. **H4 supported:** An initialized repository needs no commit graph; its metadata and unborn `HEAD` reference suffice.
5. **Object format verified:** SHA-1.

**Scope:** These findings were observed on Apple Git 2.54.0.

### Experiment 2 — Symbolic name versus object resolution (verified)

Actual terminal output:

```text
$ git symbolic-ref HEAD
refs/heads/main

$ git rev-parse --verify HEAD
fatal: Needed a single revision
Exit code: 128

$ git show-ref
Exit code: 1

$ git status --short --branch
## No commits yet on main
```

**Verified:** `HEAD` can be a syntactically valid symbolic reference (`refs/heads/main`) even though no target branch ref or commit object exists. Name resolution succeeds, while object resolution fails. The repository remains valid and `git status` reports its unborn branch. `git show-ref` finds no refs. Exit statuses above were observed directly, not inferred.


**Interpretation:** A branch name displayed in the shell prompt is not proof that an actual branch reference points to a commit. `HEAD` may name a non-existent branch reference before the first commit.

## Open questions

**Pending:** Record unresolved observations and follow-up experiments here.
