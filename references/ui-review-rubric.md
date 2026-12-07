# UI/UX Strict Review Rubric（严苛设计评审规范）

Load this reference when executing **Route C — UI/UX 严苛评审（只审不改）**. Inspect the provided screenshot, single-HTML mockup, or frontend source systematically, remain read-only unless fixes are explicitly requested, and skip generic praise.

---

## 1. Five Audit Axes（五大评审维度）

### Axis 0: Full-Viewport Consistency & Fidelity（全视口一致性 / 反偷懒与防脑补检查）
- Check whether non-focal areas (window/status bar, top header, sidebar, nav rail, message action bar, disclaimer footer, bottom composer, bottom tab bar) match the focal widget and reference baseline in precision, density, SVG craft, and token fidelity.
- Explicitly flag **common hallucination / shortcut defects**:
  - Missing or omitted bottom **Tab Bar** / navigation shell.
  - Hallucinated **Composer** layout (e.g., drawing a 2-row card with model pills when the real UI is a single-row pill with `+` and mic).
  - Mismatched **Top Header** alignment, line count, or icon style (e.g., centering a two-line pill when the real UI left-aligns a single-line pill beside a sidebar drawer icon, or inventing extra banners/strips).
  - Missing or altered **Action Bar** items, right-aligned token/duration stats, or disclaimer lines.
  - **Studio Bloat**: wrapping the app inside unsolicited multi-panel control consoles or huge side cards that steal layout/attention budget from the real UI.

### Axis 1: Layout & Spacing（布局与间距）
- Violations of `4pt/8pt` spacing scale (arbitrary magic numbers like `13px`, `19px`).
- Weak `proximity / grouping` (inner gaps larger than or equal to outer gaps; overuse of hard divider lines instead of spacing/tonal separation).
- Missing `optical alignment` (play buttons, directional chevrons, badges, icon+cap-height misalignment).
- Broken grid alignment, missing `content max-width`, cramped or wasteful above-the-fold framing, or chaotic `z-index` layering.

### Axis 2: Depth, Surface & Material（深度、表面与材质）
- Flat `#000`/`#fff`/`#888` instead of `tinted neutrals` and a clear multi-tier `elevation scale`.
- Single muddy black drop shadows instead of `layered shadows` (contact + ambient).
- Missing `hairline borders` or `inset highlights` causing surfaces to bleed into each other—especially in dark mode (`dark mode elevation parity` failure).
- Broken `concentric radii` (`outerRadius != innerRadius + gap`), inconsistent corner smoothing, or low-contrast frosted glass / scrims.

### Axis 3: Interaction & Motion（交互与动效）
- Missing `hover`, `focus-visible`, `active` (tactile press feedback), or `disabled` states.
- Generic `linear` or sluggish `ease` transitions; missing `duration scale` (`100–150ms` / `180–240ms` / `280–360ms`).
- Layout shifts (`CLS > 0`) on hover/tab switch, un-interruptible motion, abrupt pop-in without enter/exit choreography, or missing `prefers-reduced-motion`.

### Axis 4: UI/UX Principles & Micro-Craft（UI/UX 原则与微细节）
- Fails the `squint test`: competing primary buttons, unclear `visual hierarchy`, weak `affordances / signifiers`, high cognitive load.
- Missing `font-variant-numeric: tabular-nums` on counters/prices/timestamps/metrics; missing `text-wrap: balance` on headings; broken truncation/overflow.
- Emoji used instead of uniform-stroke inline SVGs; inconsistent icon stroke weights; `>= 44pt` touch target violations on mobile; placeholder copy (`Lorem ipsum`, `Item 1`).

---

## 2. Severity Tiers（缺陷分级）

- **P0 — 严重缺陷**：破坏信息层级、全屏局部偷懒/缺失 Tab Bar 或脑补错 Composer/Header 结构、喧宾夺主堆砌控制台、缺失关键交互态或无障碍焦点、严重布局溢出/CLS 抖动、对比度不达标（< WCAG AA）。
- **P1 — 工艺打磨**：破坏同心圆角、单层脏黑阴影/扁平层级、缺乏内高光或极细边框、动效曲线发飘/缺少按压反馈、未用 `tabular-nums`、缺少视觉对齐、SVG 描边不统一。

---

## 3. Output Format（输出模板）

Present findings directly in severity order using exact design vocabulary—no filler:

```markdown
### 评审结论（一句话总评）
- 整体定性 + 最核心的 1–2 个结构性问题。

### P0 严重缺陷
1. **[维度 · 精确术语] 问题位置 — 具体现象**
   - 影响：...
   - 修复方案（具体 CSS / 结构改动）：...

### P1 工艺打磨
1. **[维度 · 精确术语] 问题位置 — 具体现象**
   - 修复方案（具体 CSS / 令牌数值）：...
```
