# UI Craft Standards & Bilingual Engineering Vocabulary

Load this reference when **building or refining** high-fidelity HTML mockups (Route A) or production frontend UI (Route B).

---

## 0. Mandatory Top-to-Bottom Screen Anatomy Inventory（写 HTML 前必做整屏解剖表）

Before writing any HTML/CSS for an existing product or supplied screenshot, trace the **real rendered component files** (never `README.md` summaries) from the outermost shell to leaf nodes and lock every horizontal band below. For existing codebases, extract all 6 bands—including native Tab Bars, Headers, Composers, Action Bars, disclaimers, and icons—**autonomously from source without ever asking the user for screenshots** (user-supplied screenshots are optional bonuses, never prerequisites). In Planner → Executor handoffs, the Planner **must** embed this completed inventory directly in the plan:

1. **Outer Shell & Frame（外层壳与画布）**: Device/window frame, safe areas, status bar / Dynamic Island, background surface token, and **App-First framing** (real app UI is the sole hero; no unsolicited multi-panel Studio dashboards or bulky side control cards).
2. **Top Header（顶部导航栏）**: Exact left/center/right slot alignment (e.g., left-aligned pill next to drawer button vs centered title), exact icon shapes, single-line vs two-line title, and any real sub-bars (ban invented banners/strips).
3. **Main Content, Action Bar & Footer（主内容区、操作栏与脚注）**: Exact message/card anatomy—whether avatar/header row actually exists, exact action bar icon count/order, right-aligned metadata (tokens, duration, timestamps), and footer/disclaimer line.
4. **Bottom Composer / Primary Input（底部输入区）**: Exact row count (single-line pill vs multi-row card), exact left/right controls (`+`, model pill, mic vs send button), placeholder text verbatim, and corner radius.
5. **Bottom Navigation / Tab Bar（底部导航栏）**: Presence/absence of bottom Tab Bar, exact tab count, order, icons, active highlight shape/fill, and safe-area home indicator spacing.
6. **Real Icons & `:root` Tokens（真实图标与令牌）**: Exact SVG paths/stroke weights and `:root` CSS variables extracted from theme source/screenshots.

---

## 1. Layout & Spacing（布局与间距）

| Term (EN / 中文) | Executable Engineering Standard |
| --- | --- |
| **4pt / 8pt spacing scale**（间距刻度） | Snap all padding, gaps, and margins to `4, 8, 12, 16, 20, 24, 32, 40, 48, 64px` (or exact upstream component tokens). Ban arbitrary magic numbers (`13px`, `19px`). |
| **Grid systems & gutters**（网格与栏间距） | Explicit CSS Grid/Flex tracks, uniform gutters, outer container `max-width`; never eyeball column widths per card. |
| **Proximity / grouping**（邻近性与分组） | Inner group gap `<= 0.5×` outer group gap so visual hierarchy reads immediately without extra boxes. |
| **Dividers vs spacing**（留白替代分割线） | Default to whitespace and tonal separation first; reserve hairline dividers for dense lists or multi-column chrome where spacing alone blurs scan lines. |
| **Optical alignment**（视觉对齐） | Nudge play triangles (`+1–2px`), chevrons, badges, and icon-to-cap-height baselines so they center to the eye rather than naive bounding boxes. |
| **Visual rhythm & density**（视觉节奏与密度） | Consistent vertical cadence and density across the entire viewport—never ultra-dense focal widgets next to sparse placeholder chrome. |
| **Layering / z-index scale**（层级刻度） | Named tokens (`--z-base`, `--z-sticky`, `--z-popover`, `--z-modal`, `--z-toast`) with predictable sticky boundaries. |
| **Above the fold**（首屏构图） | Primary value, key state, and primary CTA frame cleanly inside the initial viewport without awkward clipping. |

---

## 2. Depth, Surface & Material（深度、表面与材质）

| Term (EN / 中文) | Executable Engineering Standard |
| --- | --- |
| **Tinted neutrals**（带色调的中性色） | Neutral ramps carry subtle cool or warm tint (slate/zinc/stone or subtle OKLCH chroma); ban flat `#000000`, `#ffffff`, or muddy `#888888`. |
| **Elevation scale**（高度刻度） | 3–4 distinct surface tiers (`canvas` < `surface-1` < `surface-2` < `floating/overlay`), clearly separated in both light and dark themes. |
| **Layered shadows**（多层阴影） | Combine tight contact shadow + soft ambient shadow (e.g., `0 1px 2px rgba(...), 0 8px 24px -4px rgba(...)`); ban single muddy black drop shadows. |
| **Hairline borders**（极细边框） | Subtle `1px` or `0.5px` low-opacity borders (`rgba(255,255,255,0.08)` dark / `rgba(15,23,42,0.08)` light) to crisp up edges alongside or instead of shadows. |
| **Inset highlights**（内高光） | Subtle top specular highlight (`inset 0 1px 0 rgba(255,255,255,0.06–0.5)`) on elevated cards, pills, and tactile buttons. |
| **Concentric radii**（同心圆角） | Nested rounded containers must satisfy `outerRadius = innerRadius + padding/gap` (e.g., `16px` card + `8px` padding → `8px` inner button/image). |
| **Corner smoothing / squircles**（平滑圆角） | Unified radius scale (`xs/sm/md/lg/xl/pill`) with smooth optical corner proportions. |
| **Background blur / glass & scrims**（毛玻璃与遮罩） | Use `backdrop-filter: blur(...) saturate(...)` over semi-transparent tinted fills + hairline border; pair overlays with contrast-safe gradient scrims; use subtle noise/grain only when intentional. |
| **Dark mode elevation parity**（暗色模式层级一致性） | Higher dark surfaces step up in luminance + crisp edge border rather than relying on invisible black drop shadows. |

---

## 3. Interaction & Motion（交互与动效）

| Term (EN / 中文) | Executable Engineering Standard |
| --- | --- |
| **Easing curves & spring physics**（缓动曲线与弹簧物理） | Use physics-grounded curves (`cubic-bezier(0.22, 1, 0.36, 1)` enter/settle, crisp ease-in-out for morphs, or spring physics); ban `linear` and sluggish default `ease` on UI transitions. |
| **Duration scale**（时长刻度） | Micro feedback (hover, press, toggle): `100–150ms`; state/tab/card transitions: `180–240ms`; drawers/modals/sheets: `280–360ms`. |
| **Enter / exit choreography & stagger**（进出场编排与交错） | Animate GPU-composited `transform` + `opacity` with exits faster than enters and restrained stagger (`20–40ms` per item, capped total delay). |
| **Press feedback / scale on tap**（按压反馈） | Interactive buttons/cards respond on `:active` (`transform: scale(0.975)` or crisp tonal shift) with zero sluggishness. |
| **Interruptible animation & hover intent**（可中断动画与悬停意图） | Transitions reverse smoothly mid-flight; hover states never cause layout jumps. |
| **Complete interaction states**（完整交互状态） | Every interactive element defines `default`, `hover`, `focus-visible` (clear focus ring), `active`, and `disabled`. |
| **Optimistic UI & undo over confirm**（乐观更新与撤销优先） | Instant feedback on state toggles/actions; prefer non-blocking toast with Undo over disruptive confirm modals for recoverable actions. |
| **Reduced motion**（减弱动态效果） | Respect `@media (prefers-reduced-motion: reduce)` by collapsing spatial travel to subtle opacity fades. |

---

## 4. UI/UX Principles & Micro-Craft（UI/UX 原则与微细节）

| Term (EN / 中文) | Executable Engineering Standard |
| --- | --- |
| **Squint test & visual hierarchy**（眯眼测试与视觉层级） | Squinting clearly separates primary focus, secondary metadata, and chrome without competing focal points. |
| **Progressive disclosure & cognitive load**（渐进式披露与认知负荷） | Surface essential actions upfront; tuck secondary controls into menus, popovers, or expandable drawers; provide sensible defaults. |
| **Affordances / signifiers & Fitts's law**（可供性与费茨定律） | Clickable elements look unmistakably interactive; primary actions are generous and well-placed; mobile touch targets `>= 44pt`; Doherty threshold (`<400ms` perceived response). |
| **Button hierarchy**（按钮层级） | One clear primary CTA per local context; clear differentiation across primary, secondary, ghost, and destructive actions. |
| **Typography & tabular numerals**（排印与等宽数字） | Deliberate type scale, disciplined prose measure (`55–75ch`), `font-variant-numeric: tabular-nums` on all counters/prices/dates/timestamps, `text-wrap: balance` on headings. |
| **Icon stroke weight & SVG grid**（图标描边与网格统一） | Crisp inline SVGs sharing uniform viewBox, grid, and stroke weight (`1.5px`/`1.75px`); **never** substitute emoji for UI icons. |
| **Pixel snapping, CLS & overflow**（像素对齐、零偏移与溢出态） | Zero layout shift (`CLS = 0`), clean ellipsis/line-clamp truncation, and domain-authentic copy + realistic empty/loading/error/overflow states (zero Lorem Ipsum or `Item 1`). |

---

## 5. Pre-Delivery 6-Point Pixel-Fidelity & Visual Verification Gate（交付前 6 项必过自检）

Fix every defect before handing over any HTML mockup or production UI edit:

1. **Full-Viewport Uniformity & App-First Framing（全屏零偷懒与主次克制）**: Are the top/window/status bar, navigation rail, sidebar, action bar, composer, and bottom tab bar rendered at the **exact same** pixel density as the focal widget—without unsolicited bloated Studio consoles stealing screen/attention budget?
2. **Exact Token & Geometry Parity（令牌与同心几何）**: Are all colors, spacing, radii, and borders driven by `:root` / source tokens, and do all nested elements satisfy **concentric radii** (`outer = inner + gap`) and **optical alignment**?
3. **Surface, Material & Depth Realism（材质与深度质感）**: Are elevation tiers distinct via **tinted neutrals + layered shadows + hairline borders + subtle inset highlights**, with clear dark-mode parity and contrast-safe glass/scrims?
4. **Interaction & Motion Polish（交互状态与动效细节）**: Do all interactive controls have `hover`, `focus-visible`, `active` (press feedback), and `disabled`, using physics-grounded easing curves, explicit duration tokens, zero CLS, and `prefers-reduced-motion`?
5. **Typography, SVG & Copy Completeness（排印、图标与文案）**: Do numbers/timestamps use `tabular-nums`, are all UI icons uniform inline SVGs (zero emoji stand-ins), and is all copy authentic with proper overflow truncation?
6. **Rendered Visual Self-Check（渲染截图核对）**: Open the generated standalone HTML in a local browser, capture a rendered screenshot (top + bottom if scrolled), inspect the PNG visually with `read_file`, and confirm every band matches Section 0's source-derived Anatomy Inventory & any voluntarily supplied screenshot (Header alignment/icons, Action Bar count/metadata/disclaimer, Composer rows/buttons, Bottom Tab Bar presence/order, zero clipping/overlap).
