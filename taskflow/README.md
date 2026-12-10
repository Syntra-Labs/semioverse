# taskflow

> **Task Management and Dependency Tracking Stored Directly in Your Code**  
> Standalone terminal CLI for tracking project tasks, contracts, and reviews.

---

## 1. Overview

`taskflow` tracks project tasks, contracts, and dependencies directly inside source code comments (`TODO`, `FIXME`, `SPEC`, `CONTRACT`) instead of external ticketing tools.

- **Tasks in Your Code**: Anchor tasks next to the code they describe (`requires:`, `allow:`, `forbid:`, `ensures:`).
- **Normative Patch Validation**: Pure-Python prohibition/permission/secret checks enforced before applying patches.
- **Terminal-First**: Prints unified diffs, records `.agent/reviews/` patches, and opens `$EDITOR` (`vim`) when manual editing is needed.

---

## 2. Directory Structure

```
taskflow/
├── bin/
│   ├── taskflow               # Standalone Python CLI runner
│   ├── agent -> taskflow      # Compatibility symlink
│   ├── pre_commit_gates.sh    # Pre-commit contract stubs
│   └── verify_review.sh       # Git push review trailer gate
├── docs/
│   └── architecture/          # PlantUML task lifecycle & activity models
├── Makefile
└── README.md
```

---

## 3. Installation

```bash
make install
```

Symlinks `taskflow` and `agent` into `~/.local/bin/`.

---

## 4. CLI Usage

```bash
# Scan and list all in-line tasks
taskflow --list

# Scan for unimplemented stubs (pass, ..., todo!(), sorry, empty bodies)
taskflow --stubs

# View recent file modification history
taskflow history

# Review pending patches
taskflow review

# Target a specific file or task ID
taskflow src/engine.cpp:42
```
