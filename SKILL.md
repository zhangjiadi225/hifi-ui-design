---
name: hifi-ui-design
description: Create full-page, pixel-level high-fidelity UI mockups as a single HTML file (or refine production UI / run strict 4-pillar UI/UX reviews) with interactive craft briefing, mandatory screen anatomy extraction, and visual self-verification. Use for 高保真 UI 稿、界面设计、UI 原型, redesign proposals, "不想写 UI 提示词", or "点菜式做 UI"; asks quick questions on mode, baseline, layout/spacing, depth/surface/material, interaction/motion, and visual tone, assembles strict craft constraints automatically, and delivers highest-quality one-shot output.
---

# High-Fidelity UI Design, Craft & Strict Review (Progressive Disclosure)

This is the **single unified UI skill** covering high-fidelity HTML mockups, production UI craft polish, strict UI/UX reviews, and interactive prompt assembly. Load **only** the reference file required by the active route below.

---

## Core Non-Negotiable Contract

- **Zero-Tolerance Full-Page Pixel Fidelity**: Never spend effort detailing only a focal card/modal while approximating or placeholder-boxing surrounding regions (window/status bar, top header, navigation rail, sidebar, message/action bars, bottom composer, bottom tab bar). Every visible area in the viewport must share the exact same pixel density, token fidelity, geometry precision, and surface craft.
- **App-First Framing (Anti-Studio-Bloat)**: The real app UI is the sole visual hero. Never wrap it in unsolicited multi-panel "Showcase Studio" dashboards or bulky side control cards that steal layout/attention budget; when state/theme switches are needed, use only a minimal collapsible floating pill/drawer unless the user explicitly asks for a workbench/inspector.
- **One-Shot Final Quality**: Treat the first handoff as the visually verified final production/portfolio deliverable—never emit a rough draft expecting follow-up polish rounds.

---

## Phase 0: Interactive Craft Briefing & Mode Router

Unless the user already gave a complete craft specification and explicitly asked to skip questions, start with a fast interactive briefing:

1. **Skip-Redundancy**: Inspect the user's message first and **never re-ask** any dimension already stated (target screen, task mode, baseline source, visual direction).
2. **Single Batched Questionnaire**:
   - When `ask_question` is available, send **one** batched call for only the unanswered items (unnumbered options, no "Other", no "select all that apply" wording):
     - **任务目标** (`is_multi_select: false`):
       - `(Recommended) 高保真单文件 HTML 原型 / 像素级还原（全屏同级精度一次性出成品）`
       - `生产前端页面实现 / 视觉精修（直接修改项目代码）`
       - `UI/UX 严苛评审（只审不改，输出精准术语缺陷与修复方案）`
       - `仅生成组装好的提示词（复制给其他 Agent 或会话使用）`
     - **视觉基线来源** (`is_multi_select: false`):
       - `(Recommended) 当前仓库现有源码（全量提取整页结构与真实设计令牌）`
       - `截图 / 设计稿参考（全屏逐区域像素级对照还原）`
       - `从零全新设计（自动先建完整 :root 令牌体系）`
       - `现有源码为底 + 参考风格全面升级`
     - **重点强化的工艺维度** (`is_multi_select: true`):
       - `(Recommended) 深度、表面与材质（elevation / layered shadows / hairline borders / concentric radii / glass）`
       - `布局与间距（4pt/8pt scale / grid / proximity / optical alignment / density）`
       - `交互与动效（physics easing / duration scale / active press / choreography / zero CLS）`
       - `UI/UX 原则与微细节（squint test / button hierarchy / tabular-nums / 统一内联 SVG / 溢出态）`
     - **视觉基调** (`is_multi_select: false`):
       - `(Recommended) 严格沿用现有项目视觉语言与主题`
       - `极简克制质感（tinted neutrals + 极细边框 + 细腻多层层次）`
       - `现代毛玻璃 / 轻盈材质感（frosted glass + inset highlight + 柔和阴影）`
       - `高信息密度专业工具台（tight rhythm + 强层级 + tabular-nums）`
   - **CLI Fallback**: If `ask_question` is unavailable, ask unanswered items as compact numbered choices so the user can reply with short codes (e.g., `1 1 1,3 2`).
   - **Missing Target Guard**: If target page/component/screenshot is still unnamed and mode is not `仅生成组装好的提示词`, ask 1 brief plain-text question for it before executing.
3. **Lock & Dispatch Immediately**: Print a concise 3–5 line summary of the locked **Craft Brief** (mode, baseline, emphasized craft pillars, tone), then immediately route below without asking for a second confirmation.

---

## Progressive-Disclosure Execution Routes

Read **only** the reference module(s) matching the active route:

### Route A — 高保真单文件 HTML 原型 / 像素级还原
1. Read [ui-craft-standards.md](references/ui-craft-standards.md) (and [ui-baseline-cache.md](references/ui-baseline-cache.md) when working on an existing codebase).
2. **Baseline Cache First + Top-to-Bottom Screen Anatomy Inventory (Before Writing HTML)**:
   - *Baseline Cache First (Existing Codebase)*: Check the main repository's git-ignored `.context/ui-baselines/` via `git --git-common-dir` (see `ui-baseline-cache.md`, surviving worktree deletion and never committed). Run `git diff --name-only <git_commit>..HEAD -- <watched_paths>` + `git status --short`: reuse directly on **Fresh Hit**, read only changed files on **Partial Hit**, or run full extraction + save clean base-branch cache on **Cache Miss** (never pollute the shared cache with unmerged feature-worktree UI edits).
   - *Existing product*: trace any uncached/changed render tree from the outermost shell (`_layout`, `ScreenFrame`, `NavigationShell`, `TabBar`) down to every visible leaf component (`Header`, `Message` + `ActionBar` + `Footer/Disclaimer`, `Composer`, `BottomTabBar`, `Icons`), and lock the 6-band Anatomy Inventory in `ui-craft-standards.md`.
   - **Ban README-Only Shortcuts**: Never rely on `README.md` or directory listings in place of reading the actual rendered `.tsx`/`.vue`/`.html`/`.css` component source.
   - **Dual-Model Handoff Contract**: When a Planner delegates execution to an Executor, the Planner MUST write the complete 6-band Anatomy Inventory, exact `:root` token values, exact icon list/order, and verbatim copy into the handoff plan—never delegate vague "reproduce existing page" instructions.
   - **Source-First Autonomy (Never Ask for Screenshots)**: Never ask the user to paste screenshots or launch simulators when repository source code is available. Trace **all** route/layout shells—including native tab/navigation configs (`_layout`, `NativeTabs`, `NavigationShell`, tab icon/label definitions), header slot props, composer leaf components, action bar & disclaimer components, and exact icon/theme tokens—directly from source, combining them with authentic OS visual contracts (e.g., iOS Liquid Glass tab/header geometry) to achieve full-screen fidelity autonomously. If the user *voluntarily* supplies a screenshot, cross-check every horizontal band against it; never require or request one.
   - *Greenfield*: define a complete `:root` token system upfront before markup.
   - *Scope*: read only needed frontend/style files; skip backend APIs/network clients unless requested.
3. **4-Pillar Craft Execution**: Apply all standards from `ui-craft-standards.md` across Layout & Spacing, Depth/Surface/Material, Interaction & Motion, and UI/UX & Micro-Craft. Include only demo interactions needed to communicate the design (no fake backend persistence or unrelated flows).
4. **6-Point Audit & Bounded Visual Self-Check (Look Before Shipping)**:
   - Fix every defect from the 6-point gate in `ui-craft-standards.md`.
   - **Never run heavy project builds or device simulators unless authorized, but DO open the generated standalone HTML in a local browser (e.g., `ego-browser` or `playwright` when available), take 1 rendered screenshot pass (top + bottom if scrolled), inspect the PNG visually with `read_file`, and verify every band against the Anatomy Inventory & any user screenshot** before handoff (cap fixes at 2 quick passes and close the browser session cleanly; if no browser tool is available, state that explicitly).
   - Deliver **one self-contained HTML file** (inline CSS/JS, opens directly in browser, zero frameworks/build steps) saved under git-ignored `.context/mockups/` (or artifact/scratch if `.context/` is not git-ignored). Do not emit extra spec docs/report files; link the HTML, state what can be tried, and report only checks actually performed.

### Route B — 生产前端页面实现 / 视觉精修
1. Read [ui-craft-standards.md](references/ui-craft-standards.md) (and reuse the main repository's `.context/ui-baselines/` via [ui-baseline-cache.md](references/ui-baseline-cache.md) when available to avoid re-scanning tokens/shells).
2. Extract or reuse existing project theme tokens and component patterns, implement changes preserving full-viewport consistency and the selected 4-pillar craft constraints, and verify against the Audit Gate before reporting completion.

### Route C — UI/UX 严苛评审（只审不改）
1. Read [ui-review-rubric.md](references/ui-review-rubric.md).
2. Perform a read-only audit across Axis 0 (Full-Viewport Consistency) and all 4 craft pillars, outputting severity-ranked findings (`P0` / `P1`) using exact design vocabulary and concrete CSS/component fixes.

### Route D — 仅生成组装好的提示词
1. Read [prompt-templates.md](references/prompt-templates.md) (and [ui-craft-standards.md](references/ui-craft-standards.md) if expanding selected criteria).
2. Assemble and output one clean, copy-ready prompt in a fenced `text` code block tailored to the user's selections, then stop.
