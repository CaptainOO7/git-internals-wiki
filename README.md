# Git Internals — An Evidence-Driven Laboratory

A hands-on investigation of Git's internal data structures, storage model, and version-control mechanisms.

## Methodology

Each lab follows the same sequence:

1. **Question** — what behavior or internal structure do we want to understand?
2. **Hypothesis** — what should happen, based on our current model?
3. **Baseline** — capture the state before the operation.
4. **Experiment** — run a controlled Git command.
5. **Evidence** — preserve relevant command output, object IDs, and internal state.
6. **Finding** — explain the observations and distinguish verified results from inferences.

**Evidence rule:** Do not mark a claim as experimentally verified before inspecting actual terminal output. Record Git version and platform when results can vary.

## Environment

- macOS / zsh
- Git: `git version 2.54.0 (Apple Git-157)`
- Git executable: `/usr/bin/git`
- Local experiment directory: `~/git-internals-lab`
- Documentation repository: `CaptainOO7/git-internals-wiki`

The local experiment directory was confirmed empty before initialization. For reproducibility, initial labs will explicitly select SHA-1 object format.

## Lab roadmap

| Lab | Topic | Status |
| --- | --- | --- |
| 01 | Repository initialization, HEAD, refs, and empty object database | Initial experiments verified |
| 02 | Blob objects, object encoding, hashing, and deduplication | In progress |
| 03 | Index format, staging, stat cache, and conflict stages | In progress |
| 04 | Tree objects, snapshots, and structural sharing | Verified |
| 05 | Commit identity, parents, and Merkle DAG | Experiments 1–6 verified |
| 06 | Branches, symbolic refs, HEAD, and detached HEAD | Experiments 1–5 verified |
| 07 | Reset, restore, and the three-tree model | Experiments 1–6 verified; complete |
| 08 | Fast-forward, three-way merge, and conflict resolution | Experiments 1–7 verified; complete |
| 09 | Rebase, cherry-pick, and history rewriting | Next |
| 10 | Reflog, reachability, garbage collection, and recovery | Planned |
| 11 | Packfiles and delta compression | Planned |
| 12 | Fetch, push, remote-tracking refs, and optimistic concurrency | Planned |

## Labs

- [Lab 01 — Repository Initialization](labs/01-repository-initialization.md)
- [Lab 02 — Blob and Content-Addressable Storage](labs/02-blob-content-addressable-storage.md)
- [Lab 03 — Index and Staging](labs/03-index-and-staging.md)
- [Lab 04 — Tree Objects and Snapshot Construction](labs/04-tree-snapshots.md)
- [Lab 05 — Commit Identity and DAG](labs/05-commit-identity-and-dag.md)

- [Lab 06 — Branch and HEAD](labs/06-branch-and-head.md)
- [Lab 07 — Reset and Restore](labs/07-reset-and-restore.md)

- [Lab 08 — Merge Internals](labs/08-merge-internals.md)

## Important distinction

The GitHub wiki repository stores the notes and conclusions. The local sandbox stores experimental Git objects. Keep the two separate.
