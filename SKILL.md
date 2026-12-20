---
name: code-guard
description: Full-lifecycle codebase and commit integrity auditor. Operates in two modes: inspect-commit (fast delta pre-commit/PR audit for dead code, secrets, regressions, layer leaks) and inspect-codebase (deep whole-codebase architectural sweep for pure core vs imperative shell, layer DAG enforcement, module depth, seam encapsulation, schema migrations, and churn hotspots). Backward compatible with commit-guard. Use when user asks to review changes, pre-commit audit, audit codebase, inspect architecture, check git diff, find dead code, or run /code-guard or /commit-guard.
---

# Code Guard

`code-guard` is an uncompromising full-lifecycle codebase and commit integrity auditor. It prevents software entropy by operating across two complementary scopes:
1. **`inspect-commit` (Delta Mode)**: Lightning-fast (<1.5s) pre-commit and PR gate that inspects modified lines for dead/debug code, exposed secrets, broken crypto, layer inversions, and regression risks.
2. **`inspect-codebase` (Holistic Mode)**: Deep repository-wide audit that enforces architectural layering, module depth, logic purity (pure core vs. imperative shell), seam encapsulation, forward-only migrations, and churn hotspot risk.

---

## Operating Modes & Scopes

| Mode | Command / User Triggers | Inspection Target | Execution Target |
| :--- | :--- | :--- | :--- |
| **`inspect-commit`** *(Default)* | `"review my changes"`, `"audit diff"`, `"pre-commit check"`, `"audit PR"` | Staged or unstaged working tree delta, feature branch against main, or specific commit | Fast delta scan on changed lines + untracked files |
| **`inspect-codebase`** | `"audit codebase"`, `"inspect architecture"`, `"codebase hygiene scan"`, `"find deepening opportunities"` | Full repository tree, subsystem path, or high-churn Git hotspots | Whole AST parse, layer DAG verification, purity audit, churn risk |

---

## Deterministic Heuristic Scan

You can run the bundled deterministic extraction script from the repository root to catch secrets, conflict markers, and common anti-patterns (`--generate-baseline` / `--baseline` supported for legacy debt):

- Delta commits (`inspect-commit`):
  ```bash
  python3 /path/to/code-guard/scripts/code_guard.py --mode commit --scope uncommitted --json
  ```
  Or for branch / PR review:
  ```bash
  python3 /path/to/code-guard/scripts/code_guard.py --mode commit --scope branch --base main --json
  ```
- Whole-codebase architecture (`inspect-codebase`):
  ```bash
  python3 /path/to/code-guard/scripts/code_guard.py --mode codebase --path . --hotspots --json
  ```

Defer language-specific lint, typing, and AST checks to the repo's native gates (`ruff`, `mypy`, `pytest -m tier0`, etc.) when present.

## Review Criteria & References

Focus on the highest-risk issues first, citing exact `file:line` locations and concrete fixes:

* **[CHECKLIST.md](CHECKLIST.md):** Dead/shallow modules, security/trust boundaries, downward-only Layer DAG & clean seams, concurrency/performance, error discipline, test speed budgets, and doc/contract sync.
* **[DOMAINS.md](DOMAINS.md):** Enterprise scaling, AI/LLM agent safety, container/CI security, API idempotency & SSRF, concurrency TOCTOU, WCAG AA accessibility.
* **[COMPLIANCE.md](COMPLIANCE.md):** SemVer, Conventional Commits, OWASP Top 10, NIST SP 800-175B, CWE Top 25, SLSA/SPDX.
* **[REPORT-FORMAT.md](REPORT-FORMAT.md):** Optional structured templates for commit or codebase audit reports.

When blocking issues exist (exposed secrets, layer inversions, broken migrations, leaked private state, leftover debug/test bypasses), call them out clearly so they are fixed before merge.

---

### Automated Git Hook Integration

Developers can enforce Code Guard locally on every commit by running:
```bash
python3 /path/to/code-guard/scripts/install_hook.py
```
This installs `.git/hooks/pre-commit`, running `code_guard.py --mode commit --scope staged` before every commit.
