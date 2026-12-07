---
name: hifi-ui-design
description: Create full-page, pixel-level high-fidelity UI mockups as a single HTML file (or refine production UI / run strict 4-pillar UI/UX reviews) with interactive craft briefing and automatic precision prompt assembly. Use for 高保真 UI 稿、界面设计、UI 原型, redesign proposals, "不想写 UI 提示词", or "点菜式做 UI"; asks quick questions on mode, baseline, layout/spacing, depth/surface/material, interaction/motion, and visual tone, assembles strict craft constraints automatically, and delivers highest-quality one-shot output.
---

# High-Fidelity UI Design, Craft & Strict Review (Progressive Disclosure)

This is the **single unified UI skill** covering high-fidelity HTML mockups, production UI craft polish, strict UI/UX reviews, and interactive prompt assembly. Load **only** the reference file required by the active route below.

---

## Core Non-Negotiable Contract

- **Zero-Tolerance Full-Page Pixel Fidelity**: Never spend effort detailing only a focal card/modal while approximating or placeholder-boxing surrounding regions (window/status bar, top bar, navigation rail, sidebar, list rows, avatars, icons, bottom composer). Every visible area in the viewport must share the exact same pixel density, token fidelity, geometry precision, and surface craft.
- **One-Shot Final Quality**: Treat the first handoff as the final production/portfolio deliverable—never emit a rough draft expecting follow-up polish rounds.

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
1. Read [ui-craft-standards.md](references/ui-craft-standards.md).
2. **Full-Screen Baseline Extraction**:
   - *Existing product*: trace the **entire render tree** (shell, top/window/status bar, nav/sidebar, shared primitives, CSS variables, surface colors, border opacities, shadows, radii, spacing, font stacks, real SVG paths) and extract exact `:root` tokens. Reuse a prior mockup only after auditing that non-focal areas remain accurate.
   - *Supplied reference*: inspect every quadrant systematically and faithfully reproduce proportions, spacing, contrast, radii, and typography across the whole canvas. Do not request screenshots when frontend code suffices; ask only for unresolvable material ambiguities.
   - *Greenfield*: define a complete `:root` token system upfront before markup.
   - *Scope*: read only needed frontend/style files; skip backend APIs/network clients unless requested.
3. **4-Pillar Craft Execution**: Apply all standards from `ui-craft-standards.md` across Layout & Spacing, Depth/Surface/Material, Interaction & Motion, and UI/UX & Micro-Craft. Include only demo interactions needed to communicate the design (no fake backend persistence or unrelated flows).
4. **5-Point Pre-Delivery Audit & Output**: Fix every defect from the 5-point gate in `ui-craft-standards.md` before handoff. Deliver **one self-contained HTML file** (inline CSS/JS, opens directly in browser, zero frameworks/build steps) saved under git-ignored `.context/mockups/` (or artifact/scratch if `.context/` is not git-ignored). Do not emit extra spec docs/scripts or run unsolicited builds/simulators; link the HTML and list what can be tried.

### Route B — 生产前端页面实现 / 视觉精修
1. Read [ui-craft-standards.md](references/ui-craft-standards.md).
2. Extract existing project theme tokens and component patterns, implement changes preserving full-viewport consistency and the selected 4-pillar craft constraints, and verify against the 5-point Audit Gate before reporting completion.

### Route C — UI/UX 严苛评审（只审不改）
1. Read [ui-review-rubric.md](references/ui-review-rubric.md).
2. Perform a read-only audit across Axis 0 (Full-Viewport Consistency) and all 4 craft pillars, outputting severity-ranked findings (`P0` / `P1`) using exact design vocabulary and concrete CSS/component fixes.

### Route D — 仅生成组装好的提示词
1. Read [prompt-templates.md](references/prompt-templates.md) (and [ui-craft-standards.md](references/ui-craft-standards.md) if expanding selected criteria).
2. Assemble and output one clean, copy-ready prompt in a fenced `text` code block tailored to the user's selections, then stop.
