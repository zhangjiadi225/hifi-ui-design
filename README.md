# hifi-ui-design

A unified AI agent skill for **full-page pixel-level UI mockups**, **4-pillar UI craft execution**, **interactive craft briefing**, and **strict UI/UX reviews**, structured with **progressive disclosure**.

## Key Capabilities & Fidelity Gates

- **Worktree-Safe UI Baseline Cache**: Resolves the main repository's git-ignored `.context/ui-baselines/` via `git --git-common-dir` (shared across worktrees, survives worktree deletion, never committed) with `git diff` incremental freshness checks—saving ~80% token cost on repeat mockups without drifting from real source.
- **Mandatory Top-to-Bottom Screen Anatomy Inventory**: Before writing HTML, traces the real rendered component tree (outer shell, top header, content & action bar/footer, bottom composer, bottom tab bar, real SVG icons, `:root` tokens)—banning `README.md`-only shortcuts and enforcing full Planner-to-Executor specification handoffs.
- **App-First Framing (Anti-Studio-Bloat)**: Keeps the real app UI as the sole visual hero—no unsolicited multi-panel showcase studios or bulky control cards stealing attention from the actual product screen.
- **Zero-Tolerance Full-Page Pixel Fidelity**: Every visible band in the viewport matches the focal area's exact density, token fidelity, and geometry precision.
- **Bounded Browser Visual Self-Check**: Opens the generated standalone HTML in a local browser, inspects rendered screenshots visually against the Anatomy Inventory & any supplied reference, and fixes discrepancies before handoff.
- **Phase 0 Interactive Craft Briefing**: Asks quick, non-redundant questions (mode, baseline source, emphasized craft dimensions, visual tone), automatically assembles exact design constraints, and dispatches directly.
- **Progressive Disclosure**: Keeps `SKILL.md` lean and loads only the module required by the selected route:
  - **Route A — Single-File HTML Mockup / Pixel-Level Reconstruction** → loads `references/ui-craft-standards.md`
  - **Route B — Production UI Implementation / Visual Polish** → loads `references/ui-craft-standards.md`
  - **Route C — Strict UI/UX Review (Read-Only)** → loads `references/ui-review-rubric.md`
  - **Route D — Prompt-Only Assembly** → loads `references/prompt-templates.md`

## Directory Structure

```text
hifi-ui-design/
├── SKILL.md                           # Entry point: non-negotiable contract, Phase 0 router, and route rules
├── agents/
│   └── openai.yaml                    # Codex UI metadata & default prompt
└── references/
    ├── ui-baseline-cache.md           # Worktree-safe main-repo .context/ui-baselines/ cache & git-diff check
    ├── ui-craft-standards.md          # 6-band Anatomy Inventory, 4-pillar craft standards, 6-point audit gate
    ├── ui-review-rubric.md            # Axis 0 + 4-pillar review rubric, hallucination tells, P0/P1 output format
    └── prompt-templates.md            # Copy-ready prompt templates & symptom→vocabulary quick-fix phrases
```

## Installation

### Via `skills` CLI

```bash
npx skills add zhangjiadi225/hifi-ui-design
```

### Manual Clone + Symlink

Clone once and symlink into whichever agent skill directories you use:

```bash
git clone https://github.com/zhangjiadi225/hifi-ui-design.git ~/.codex/skills/hifi-ui-design

# Optional symlinks for Antigravity / Gemini, Claude Code, etc.
ln -s ~/.codex/skills/hifi-ui-design ~/.gemini/config/skills/hifi-ui-design
ln -s ~/.codex/skills/hifi-ui-design ~/.claude/skills/hifi-ui-design
```
