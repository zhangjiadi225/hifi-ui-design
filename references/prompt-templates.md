# Reusable UI Prompt Templates & Quick-Fix Phrases

Load this reference when executing **Route D — 仅生成组装好的提示词** or when the user asks for copy-ready prompt templates / short precision refinement phrases.

---

## Template A：高标准 UI 设计 / 像素级还原 Prompt（一次性出最高质量成品）

```text
使用 $hifi-ui-design，以【现有前端源码 / 附图视觉参考 / 以下产品需求】为唯一视觉基线，跳过交互问卷，一次性交付最高质量的最终成品（单文件 HTML，不允许先交草稿再迭代）。

硬性要求：
1. **全页面同级像素精度（严禁局部偷懒）**：除核心功能区外，页面四周的所有区域（窗口栏/状态栏、顶部导航、侧边栏、列表项、头像、SVG 图标、底部栏、弹窗/浮层）必须保持完全一致的像素级还原度与信息密度，严禁用简化色块或粗略结构敷衍非焦点区。
2. **布局与间距**：严格执行 4pt/8pt spacing scale、明确的 grid system 与 content max-width；优先用 proximity/grouping 与留白而非堆砌分割线；图标与文字执行 optical alignment。
3. **深度、表面与材质**：建立清晰的 elevation scale 与 tinted neutrals 色阶；使用 layered shadows + hairline borders + subtle inset highlights 塑造触感层级；所有嵌套容器严格满足 concentric radii（outer = inner + gap）；半透明浮层使用细腻的 backdrop-filter glass 与对比度安全的 scrim。
4. **交互与动效**：为所有可交互元素提供完整状态（hover / focus-visible / active 按压缩放 / disabled）；使用物理感 easing curves 与分档 duration scale（微反馈 120ms、状态切换 200ms、抽屉/弹窗 300ms），保证零 CLS 布局抖动与 prefers-reduced-motion 降级。
5. **UX 与微细节**：通过 squint test 检验主次层级；数字/时间/指标强制 tabular-nums；所有图标采用统一 stroke weight 的真实内联 SVG（禁止用 emoji 充当 UI 图标）；文案真实可信，做好长文本截断与溢出保护。

交付前请按全屏一致性、几何圆角、材质深度、动效状态、SVG/排印五项自检并修复全部瑕疵后再输出。
```

---

## Template B：UI/UX 深度评审 Prompt（四维严苛审查）

```text
使用 $hifi-ui-design（严格评审模式，只审不改），对当前【界面截图 / HTML 原型 / 前端页面源码】做全屏级 UI/UX 深度评审：
1. **全屏一致性与布局间距**：是否存在“局部精细、周边偷懒”？spacing scale、grid/gutters、proximity、optical alignment、visual rhythm 是否严谨？
2. **深度、表面与材质**：elevation scale 是否清晰？是否用了 layered shadows 而非单层脏黑阴影？hairline borders、inset highlights、concentric radii、glass/scrim 对比度是否到位？
3. **交互与动效**：hover/focus-visible/active/disabled 是否齐全？easing curves 与 duration scale 是否自然克制？是否存在生硬闪现、CLS 偏移或缺少按压反馈？
4. **UI/UX 原则与排印细节**：能否通过 squint test？button hierarchy、cognitive load、affordances、tabular-nums、SVG 图标统一性、边界/空状态/溢出处理是否达标？

请直接按「P0 严重缺陷 / P1 工艺打磨 / 具体 CSS 或结构修复方案」输出，使用精准设计术语逐项定位，不要泛泛夸奖。
```

---

## Template C：高频精准精修“点菜词”（问题症状 → 一句话英文指令）

- **周边区域在糊弄** → `Eliminate partial-zone shortcuts: bring the navigation rail, top bar, secondary lists, and footer chrome to the exact same pixel-level density, SVG fidelity, and token precision as the focal area.`
- **卡片扁平像线框** → `Add a 3-tier elevation scale with tinted neutrals, layered shadows, subtle inset top highlights, and 1px hairline borders.`
- **嵌套圆角别扭** → `Fix corner geometry with strict concentric radii (outerRadius = innerRadius + padding).`
- **全靠分割线硬隔开** → `Replace excessive dividers with proximity grouping on an 8pt spacing scale and subtle tonal surface separation.`
- **图标和文字没视觉对齐** → `Apply optical alignment to icon-text baselines and asymmetric icons.`
- **数字列表/倒计时/价格跳动** → `Enforce font-variant-numeric: tabular-nums across all counters, metrics, and timestamps.`
- **动效发飘或死板** → `Use physics-grounded ease-out curves with a disciplined duration scale (120ms micro, 200ms state, 300ms overlay), active press scale(0.975), and zero layout shift.`
