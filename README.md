# hifi-ui-design

A unified AI agent skill for **full-page pixel-level UI mockups**, **4-pillar UI craft execution**, **interactive craft briefing**, and **strict UI/UX reviews**, structured with **progressive disclosure**.

## Key Capabilities

- **Zero-Tolerance Full-Page Pixel Fidelity**: Explicitly bans partial-zone shortcuts—every visible region (top/window/status bars, nav rails, sidebars, lists, avatars, inline SVGs, bottom composers, overlays) must match the focal area's exact density, token fidelity, and geometry precision.
- **One-Shot Final Quality**: Treats the first deliverable as production/portfolio-grade instead of an unpolished draft.
- **Phase 0 Interactive Craft Briefing**: Asks quick, non-redundant questions (mode, baseline source, emphasized craft dimensions, visual tone), automatically assembles exact design constraints, and dispatches directly to the right workflow.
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
    ├── ui-craft-standards.md          # 4-pillar craft standards, bilingual vocabulary, 5-point audit gate
    ├── ui-review-rubric.md            # Axis 0 + 4-pillar review rubric, AI-slop red flags, P0/P1 output format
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
