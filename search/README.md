# router-search

> **Fast C++20 Hybrid Code Search CLI**  
> Pure C++20 with zero third-party dependencies.

---

## 1. Overview

`router-search` combines:
- **Fuzzy File Matching**: Fast path matching with word boundary and camelCase/snake_case detection.
- **Full-Text BM25 Ranking**: Keyword content search with 5-line proximity scoring and typo tolerance.
- **Code Symbol Detection**: Extracts and boosts function definitions, classes, structs, and `CONTRACT`/`SPEC`/`TODO` markers across C/C++, Rust, Python, Go, TypeScript, Lua, and Lean.

---

## 2. Directory Layout

```
search/
├── include/router/search_engine.h
├── src/
│   ├── search_engine.cpp      # BM25 + FZF hybrid repository search implementation
│   ├── search_engine.h        # Internal header
│   └── search_cli.cpp         # CLI driver
├── tests/test_search.cpp
├── specs.lean                 # Formal state-transition specification
├── CMakeLists.txt
├── Makefile
└── README.md
```

---

## 3. Build & Install

```bash
make all       # Build bin/router-search and bin/test_search
make test      # Run unit tests
make install   # Install router-search to ~/.local/bin
```

---

## 4. CLI Usage

```bash
# Search current directory for a symbol or keyword
router-search "handle_connection"

# Search a specific repository path
router-search -d /path/to/repo "StateEngine"

# Print only matching file paths (useful for xargs, fzf, or scripts)
router-search -l "matrix_multiply"

# Output raw JSON for programmatic tools
router-search --json "solve_puzzle"

# Limit maximum results (default 30)
router-search -n 10 "tokenizer"
```
