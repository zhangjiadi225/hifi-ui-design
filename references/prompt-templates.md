# Reusable UI Prompt Templates & Quick-Fix Phrases

Load this reference when executing **Route D — 仅生成组装好的提示词** or when the user asks for copy-ready prompt templates / short precision refinement phrases.

---

## Template A：高标准 UI 设计 / 像素级还原 Prompt（一次性出最高质量成品）

```text
使用 $hifi-ui-design，以【现有前端源码 / 附图视觉参考 / 以下产品需求】为唯一视觉基线，跳过交互问卷，一次性交付最高质量的最终成品（单文件 HTML，不允许先交草稿再迭代）。

硬性要求：
1. **写 HTML 前先做自上而下整屏解剖**：从最外层导航壳追到所有叶子组件源码（禁止只看 README 脑补），逐层锁定外框与状态栏、顶栏左右对齐与图标、消息流与操作栏/免责声明、底部输入区行数与按钮、底部 Tab Bar 是否存在与顺序、真实 SVG 与 :root 令牌。
2. **全屏同级像素精度 & App-First 克制构图**：真机/应用界面本体必须是绝对主角，禁止擅自包裹庞大的 Studio 控制台或大块调试卡片抢占注意力；页面四周（顶栏、状态栏、侧边栏、操作栏、输入框、底部导航）与焦点区域保持完全一致的像素精度。
3. **布局与间距**：严格执行 4pt/8pt spacing scale、明确的 grid system 与 content max-width；优先用 proximity/grouping 与留白而非堆砌分割线；图标与文字执行 optical alignment。
4. **深度、表面与材质**：建立清晰的 elevation scale 与 tinted neutrals 色阶；使用 layered shadows + hairline borders + subtle inset highlights 塑造触感层级；所有嵌套容器严格满足 concentric radii（outer = inner + gap）；半透明浮层使用细腻的 backdrop-filter glass 与对比度安全的 scrim。
5. **交互与动效**：为所有可交互元素提供完整状态（hover / focus-visible / active 按压缩放 / disabled）；使用物理感 easing curves 与分档 duration scale（微反馈 120ms、状态切换 200ms、抽屉/弹窗 300ms），保证零 CLS 布局抖动与 prefers-reduced-motion 降级。
6. **UX 与微细节 & 视觉自检**：通过 squint test 检验主次层级；数字/时间/指标强制 tabular-nums；所有图标采用统一 stroke weight 的真实内联 SVG（禁止用 emoji 充当 UI 图标）；生成后用本地浏览器打开渲染截图，核对整屏各区域无误后再交付。
```

---

## Template B：UI/UX 深度评审 Prompt（四维严苛审查）

```text
使用 $hifi-ui-design（严格评审模式，只审不改），对当前【界面截图 / HTML 原型 / 前端页面源码】做全屏级 UI/UX 深度评审：
1. **全屏一致性与布局间距**：是否存在“局部精细、周边偷懒”、丢失 Tab Bar、脑补错 Composer/Header 或 Studio 控制台喧宾夺主？spacing scale、grid/gutters、proximity、optical alignment、visual rhythm 是否严谨？
2. **深度、表面与材质**：elevation scale 是否清晰？是否用了 layered shadows 而非单层脏黑阴影？hairline borders、inset highlights、concentric radii、glass/scrim 对比度是否到位？
3. **交互与动效**：hover/focus-visible/active/disabled 是否齐全？easing curves 与 duration scale 是否自然克制？是否存在生硬闪现、CLS 偏移或缺少按压反馈？
4. **UI/UX 原则与排印细节**：能否通过 squint test？button hierarchy、cognitive load、affordances、tabular-nums、SVG 图标统一性、边界/空状态/溢出处理是否达标？

请直接按「P0 严重缺陷 / P1 工艺打磨 / 具体 CSS 或结构修复方案」输出，使用精准设计术语逐项定位，不要泛泛夸奖。
```

---

## Template C：高频精准精修“点菜词”（问题症状 → 一句话英文指令）

- **周边区域在糊弄 / 缺了底栏或输错框** → `Eliminate partial-zone shortcuts: trace the full screen anatomy from top bar and action bar to composer and bottom tab bar, matching the exact real component layout, icon count, and token precision.`
- **外围控制台喧宾夺主** → `Keep the app UI as the sole visual hero (App-First framing): remove unsolicited studio dashboards or bulky side control cards, using at most one minimal collapsible floating control pill.`
- **卡片扁平像线框** → `Add a 3-tier elevation scale with tinted neutrals, layered shadows, subtle inset top highlights, and 1px hairline borders.`
- **嵌套圆角别扭** → `Fix corner geometry with strict concentric radii (outerRadius = innerRadius + padding).`
- **全靠分割线硬隔开** → `Replace excessive dividers with proximity grouping on an 8pt spacing scale and subtle tonal surface separation.`
- **图标和文字没视觉对齐** → `Apply optical alignment to icon-text baselines and asymmetric icons.`
- **数字列表/倒计时/价格跳动** → `Enforce font-variant-numeric: tabular-nums across all counters, metrics, and timestamps.`
- **动效发飘或死板** → `Use physics-grounded ease-out curves with a disciplined duration scale (120ms micro, 200ms state, 300ms overlay), active press scale(0.975), and zero layout shift.`
