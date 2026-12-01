# Lab 01 — Repository Initialization

**Status:** Questions prepared; experiment not yet executed  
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

## Evidence

**Pending:** Paste terminal output after executing the experiment.

## Verified findings

**Pending:** To be written after inspecting evidence, including any differences from hypotheses.

## Open questions

**Pending:** Record unresolved observations and follow-up experiments here.
