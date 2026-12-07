# UI Baseline Cache (Worktree-Safe & Incremental)

Load this reference in **Route A** or **Route B** when working in an existing codebase to avoid re-scanning dozens of theme/shell source files on every task while keeping baseline fidelity rock-solid and never committing cache files to git.

---

## 1. Worktree-Safe Cache Root Resolution (Survives Worktree Deletion, Never Committed)

Always resolve the **main repository's** root via `--git-common-dir` so baselines are shared across all linked git worktrees and survive temporary worktree cleanup:

```bash
COMMON_DIR="$(git rev-parse --path-format=absolute --git-common-dir 2>/dev/null || true)"
MAIN_ROOT="${COMMON_DIR:+$(dirname "$COMMON_DIR")}"
```

Choose `<baseline-root>` in this strict order:
1. **Main Repo `.context/ui-baselines/`** (Preferred): Use `"$MAIN_ROOT/.context/ui-baselines/"` **only** when `$MAIN_ROOT` is non-empty, not a bare repo, and `git -C "$MAIN_ROOT" check-ignore -q .context` succeeds (exit code `0`).
2. **User Cache Fallback**: If `.context` is not git-ignored, or outside a normal git worktree, use `"$HOME/.cache/hifi-ui-design/<repo-slug>/"`.

**Hard Rule**: Never store reusable baseline caches inside a linked worktree's temporary `.context/`, and **never** `git add` or commit baseline cache files.

---

## 2. Cache Directory Layout

```text
<baseline-root>/
├── tokens.css                  # Extracted :root CSS tokens (light + dark, spacing, radii, shadows, typography)
├── icons.svg                   # Real inline SVG symbols/paths for persistent chrome & controls
└── screens/
    ├── <screen>.baseline.md    # YAML metadata + verified 6-band Screen Anatomy Inventory
    └── <screen>.shell.html     # Optional visually-verified unmodified shell HTML/CSS baseline
```

`<screen>.baseline.md` frontmatter format:

```yaml
---
screen: chat
git_commit: <40-char-base-commit-sha>
watched_paths:
  - packages/design-tokens/src/styles/
  - src/frontend/appShell/navigation/
  - src/frontend/appShell/header/MainHeader/
  - src/frontend/components/Composer/
  - src/frontend/features/chat/components/
---
```

---

## 3. 3-Way Incremental Freshness Check (Near-Zero Tokens)

When `<baseline-root>/screens/<screen>.baseline.md` exists, check freshness before reading component source files:

```bash
git diff --name-only <git_commit>..HEAD -- <watched_paths...>
git status --short -- <watched_paths...>
```

1. **Fresh Hit (`0` changed files in `git diff` and `git status`)**:
   - Load `tokens.css`, `icons.svg`, `<screen>.baseline.md` (and `<screen>.shell.html` if present) directly.
   - **Skip** re-reading all those UI source files—jump straight to applying the requested design changes!
2. **Partial Hit (only a few watched files changed)**:
   - Reuse the cached baseline files and read **only** the specific files listed by `git diff` / `git status` to update the affected bands.
3. **Cache Miss (no `<screen>.baseline.md` yet)**:
   - Run one full Top-to-Bottom Anatomy Extraction from real component source (`ui-craft-standards.md` Section 0) and persist `tokens.css`, `icons.svg`, and `<screen>.baseline.md` (plus optional `<screen>.shell.html` once visually verified).

---

## 4. Worktree Branch Pollution Guard

- **Clean Base-Branch Writes Only**: Only write or overwrite `<baseline-root>` in the main repository when `watched_paths` reflect clean base-branch state (e.g., on the default branch or when the current feature branch has no unmerged experimental UI edits in `watched_paths`).
- **Feature-Worktree Isolation**: If the current linked worktree contains unmerged UI edits inside `watched_paths`, reuse the shared baseline from `$MAIN_ROOT/.context/ui-baselines/` as read-only and apply the current worktree's diffed files **in-memory for this task only**—never overwrite the shared main-repo baseline with unmerged feature-branch state.
