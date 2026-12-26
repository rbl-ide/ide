# Out-of-Scope Findings & Upstream Core Blockers Ledger

Entries logged here follow `AGENTS.md` Section "Out-of-Scope Findings & Defect Protocol"
and `docs/FUTURE_ROADMAP_AND_DEFERRED.md` Section 31.1 (`[BLOCKED_BY_CORE]` / `[COMPILER_REGRESSION]`).

| ID | Status | Target Component | Summary | Reproduction Snippet | Upstream Link |
|---|---|---|---|---|---|
| OOS-IDE-005-01 | `[BLOCKED_BY_CORE]` | tree-sitter-redblue | Runtime lacks an integer predicate (`math.is_integer` / `is_integer`); `math.floor` exists. Worker works around it with floor equality + finite/range checks for non-negative integer validation, but upstream core should provide `math.is_integer` for exact typing. | `try say to_text(math.is_integer(3)) catch error say "unavailable" end` | rbl-ide/core |
