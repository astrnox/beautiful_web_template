# Halftone Sky Editorial

> 来源：外部 SaaS 产品落地页（品牌信息已脱敏，来源 URL 略；示例文案与名称均为测试数据）

## 基本信息

| 属性 | 值 |
|------|-----|
| 风格ID | `halftone-sky-editorial` |
| 显示名称 | Halftone Sky Editorial |
| 模式 | Light（支持 Dark，Token 整体翻转） |
| 字体类型 | sans-serif（系统 UI 栈）+ mono（系统等宽栈）点缀 |
| 描述 | 晴空蓝半调云首屏 + 暖中性编辑式排版 + 像素位图字标 + 等宽徽章 + 黑白纪实照片收尾的开发者工具落地页风格。 |

## 布局创意 (Layout Ideas)

### 公告条 + 导航

- 顶部一条 44px 高的暖黑公告条（`sticky top:0`，`z-index:50`），整条可点击，文字 15px/500 居中 + 右侧 16px 箭头图标。
- 其下 57px 高白色导航（`sticky top:44px`，`z-index:40`，1px 暖灰底边），内部 `max-w-7xl`（1280px）+ 左右 32px 内边距，三栏网格 `auto / minmax(0,1fr) / auto`：左为 36×36 像素 logo，中间为弹性留白，右侧为可横向滚动的链接区（带 scroll-timeline 边缘遮罩）+ 登录链接 + 32px 高暖黑主按钮。

### Hero

- 整块 `isolate` 容器，底层为通栏天空层（线性渐变 + 半调点阵云；也可用 `object-cover` 通栏图片替换），上层 `max-w-xl`（576px）文案列，`padding-top` 96px、左右 32px。
- 文案列自上而下：像素位图字标（224×34，`mask-image` + `bg-current`，下边距 32px）→ 两行主标题（36px/600，行高 40px，字距 -0.9px，白色；第一行静态、第二行乱码解码轮换，下边距 32px）→ `grid-cols-2` 的 CTA 与引言组（按钮 250×40 + 斜体引言 + 20px 头像署名）。
- 下方是通栏应用窗口 mockup：外层 `max-w-[1920px]` + 左右 32px 内边距，内层 `overflow-hidden rounded-xl`（12px）窗口，窗口内为三栏（侧栏 / 对话区 / 变更面板）。

### Logo 墙

- `px-4 pb-16 pt-6` 的通栏区块：居中 24px/600 标题（配 `sr-only` 副本），其下 `max-w-2xl`（672px）的 4 列 × 2 行网格（`gap` 16px，≥640px 24px），每格 `h-8`（≥640px `h-10`）居中放置灰度字标。

### 特性演示区（×4）

- 每个区块 `max-w-3xl`（768px）居中、`grid gap-6`（24px）、`py-12 sm:py-16`（48/64px）、左右内边距 16/24/32px。
- 结构固定为：标题行（24px/600，`mb-3`，可带行内徽标）→ 一段 16px/24px 暖灰说明 → `aspect-video`（16:9）演示框（`rounded-xl` 12px + 1px 暖灰边 + 白底）→ 可选的带箭头文字链接。
- 演示框内是脚本化循环的产品演示：协作成员列表、云沙箱点阵加载器 + 终端日志、Agent 对话气泡、跨端设备 mockup + 三枚等宽平台按钮。

### 证言区

- `px-8 py-24 sm:py-32` 通栏区块，内层 `max-w-6xl`（1152px）；`md` 起 2 列网格（`gap-x-16 gap-y-24`，≥1024px `gap-x-24`）。
- 每张卡片无边框无底色：24px/600 大引言（`text-pretty`）+ 40px 圆形头像 + 姓名（14px/500）+ 职位（14px 暖灰，单行截断）+ 16px 认证图标与公司小标。

### 更新日志

- 顶部 1px 暖灰分隔线，`py-16 sm:py-24`（64/96px），内层 `max-w-6xl`。
- 标题（24px/600）→ 一句斜体引言链接（14px 斜体，下划线色为边框色）→ 横向 snap 轮播（`snap-x snap-mandatory overflow-x-auto`，`gap-4`，卡片 `snap-start`，移动端 `w-[min(82vw,24rem)]`、`md` 起自适应 3 列）→ "查看全部"带箭头链接。
- 卡片为直角（`border-radius:0`）+ 1px 暖灰边 + 白底 + 24px 内边距：等宽大写版本徽章 + 12px 日期 → 16px/600 标题（两行截断）。

### 黑白照片 CTA

- `max-w-7xl`（1280px）居中、`min-h-[24rem]`（≥640px `32rem`）的 `isolate` 容器，垂直居中内容。
- 背景层：`absolute inset-0 -z-10` + `mask-image: linear-gradient(to bottom, transparent 0%, rgba(0,0,0,.12) 3%, rgba(0,0,0,.35) 7%, rgba(0,0,0,.65) 12%, rgba(0,0,0,.88) 16%, #000 20%, #000 100%)` 顶部羽化；内含 `object-cover` 黑白照片 + `bg-black/40` 压暗层 + 左右各 96px 的白→透明渐隐（仅 ≥1280px 显示）。
- 内容：居中 36px/700 白色标题（两行）+ 40px 高白底按钮（带双图标竖向互换）。

### 页脚

- 1px 顶部边 + 静音底（`#fafaf9`），`pt-16 pb-12`（64/48px），左右 32px；内层 `max-w-6xl`。
- 4 列链接网格（`grid-cols-2` → `md:grid-cols-4`，`gap-x-8 gap-y-10`，≥1024px `gap-x-12`），链接 14px/20px 暖黑，悬停变淡至 70%。
- 底部一行 `mt-16` 的资质/版权行（14px 暖灰，`gap-x-4`）。

---

## 完整提示词 (Full Prompt)

# 设计风格：Halftone Sky Editorial

## 设计哲学

### 核心原则

1. **一处高饱和，其余全部退让**。只有首屏天空是彩色（晴空蓝 + 白色半调云），从 Logo 墙开始整页回到白底 + 暖黑文字 + 暖灰细边。色彩预算只花在"第一眼情绪"上。
2. **诚实的产品演示优先于装饰**。动效只服务三件事：让标题"活"起来（乱码解码）、让产品演示自己跑起来（点阵加载器、终端日志、对话气泡）、让阅读有秩序（错峰入场）。没有视差、没有发光、没有装饰性粒子。
3. **手工像素感与编辑式秩序并存**。像素位图字标、半调点阵云、等宽大写徽章带来"印刷/终端"的手工感；暖中性色阶、1px 细边、24px 卡片内边距带来编辑式的克制。
4. **系统字体即立场**。营销页不加载任何 webfont：正文与标题用系统 UI 栈，等宽用系统等宽栈。这既是性能选择，也是不抢产品 UI 字体（产品内才用可变字体）的取舍。
5. **边框而非阴影**。层级靠 1px 暖灰边 + 极少量静音面色块建立，全页只有 3 处阴影（CTA 按钮、头像描边、在线点白环）。

### 视觉气质

**情感关键词**：

- *晴空* — 首屏像一张晴天的明信片：通透、高饱和、向上。
- *半调印刷* — 云是抖动点阵而非柔和渐变，带印刷品的颗粒与网点。
- *像素手工* — 字标是位图点阵，像素格子清晰可数。
- *终端诚实* — 等宽小字、`›` 提示符、版本号徽章，信息以"日志"的方式直给。
- *编辑克制* — 大量白底、细边、24px 留白，标题小而准（24px/600），不靠超大字号撑场面。

**此设计不是什么**：

- 不是玻璃拟态 / 毛玻璃卡片（无 `backdrop-filter`，全页 0 处）。
- 不是暗色霓虹或渐变堆叠（除首屏天空外无渐变背景）。
- 不是圆润卡通（按钮 6px、徽章 2px、更新日志卡片 0px 圆角）。
- 不是"满屏动效"（无 canvas / video / 视差，滚动驱动效果只有 1 处导航遮罩）。
- 不是衬线杂志风（斜体引言用的是系统无衬线的 italic，不是衬线体）。

### 此风格的 DNA

#### 1. 半调点阵云天空首屏
通栏天空图（顶 `#2388e7` → 中 `#339bf1` → 底 `#5bc5f6`），云层以抖动点阵呈现而非柔和渐变；文字直接压在图上（标题白色，引言与署名用暖黑）。出现位置：Hero 背景层。

#### 2. 像素位图字标（mask + currentColor）
字标不是字体也不是图片：`span` 设 `bg-current` + `mask-image` 位图 + `mask-size: contain` + `mask-position: left center`，因此颜色跟随文字色（浅色模式白色、深色模式自动跟随）。出现位置：Hero 文案列顶部、导航 logo。

#### 3. 标题乱码解码轮换
主标题第二行在多个短语间循环，切换时逐字符显示随机小写字母与 `.`，约 0.6s 内从左向右逐位"锁定"为新短语；`opacity` 全程为 1。出现位置：Hero H1。

#### 4. 暖中性色阶 + 1px 细边
`#2c2826` 暖黑（不用纯黑）、`#756f6c` 暖灰文字、`#eae8e6` 细边、`#fafaf9` 静音面、`#faf7f5` 高亮气泡面。出现位置：全页。

#### 5. 16:9 演示框里的脚本化循环演示
每个特性区块都有一块 16:9、12px 圆角、1px 边的演示框，框内组件按固定节奏循环揭示（500ms 淡入 + 上移 + 去模糊；点阵加载器 0.9167s 无限循环）。出现位置：4 个特性区块。

#### 6. 等宽大写暖棕徽章
`font-mono` + `uppercase` + `letter-spacing: 0.6px` + 2px 圆角 + `#f8f7f6` 底 + `#f3ece7` 边 + `#7d5e59` 文字，用于版本号、状态标签。出现位置：更新日志卡片、演示框内标签。

#### 7. 黑白纪实照片 + 顶部羽化遮罩收尾
页面最后一屏是黑白照片（`bg-black/40` 压暗 + 顶部 0→20% 渐显遮罩 + 左右白→透明渐隐），上面压 36px/700 白字与白底按钮。出现位置：CTA 区块。

---

## 设计 Token 系统（DNA）

### 色彩策略

**色彩聚焦**：全页只有两个色彩家族——首屏的晴空蓝（3 个色阶 + 云白）与贯穿全页的暖中性灰阶；功能色仅 3 个（在线绿 `#00c758`、成功绿 `#16a249`、交通灯三色）。禁止引入第三个彩色家族。

| Token | 值 | 用法与上下文 |
|:------|:------|:----------------|
| `--background` | `#ffffff` | 页面底色、导航底、演示框底、卡片底 |
| `--foreground` | `#2c2826` | 主文字、导航文字、主按钮底、公告条底 |
| `--muted` | `#fafaf9` | 页脚底、演示框内侧栏底、描边按钮悬停底 |
| `--muted-foreground` | `#756f6c` | 正文说明、日期、署名职位、次要链接 |
| `--border` | `#eae8e6` | 唯一边框色（1px），导航底边、卡片、演示框、描边按钮 |
| `--primary` | `#413030` | 聚焦环颜色、键盘 outline |
| `--primary-foreground` | `#f3f2f1` | 主按钮文字（浅色模式下用 `--background` 亦可） |
| `--secondary` | `#fafaf9` | 次要面（与 `--muted` 同值） |
| `--highlight` | `#faf7f5` | 对话气泡（用户消息）底色 |
| `--highlight-foreground` | `#594545` | 气泡内文字 |
| `--positive` | `#16a249` | 成功状态文字（如"已就绪"） |
| `--tip-secondary` | `#f8f7f6` | 徽章底色 |
| `--tip-secondary-border` | `#f3ece7` | 徽章边框 |
| `--tip-muted` | `#7d5e59` | 徽章文字（暖棕） |
| `--sky-900` | `#2388e7` | 首屏天空顶部 |
| `--sky-700` | `#2789ea` | 首屏天空上部 |
| `--sky-500` | `#339bf1` | 首屏天空中部 |
| `--sky-300` | `#4badf2` | 首屏天空下部 |
| `--sky-100` | `#5bc5f6` | 首屏天空底部（地平线） |
| `--cloud` | `#ffffff` | 半调云亮点（点阵） |
| `--presence` | `#00c758` | 在线状态点 |
| `--traffic-red` | `#ff6568` | 窗口交通灯 |
| `--traffic-amber` | `#fcbb00` | 窗口交通灯 |
| `--traffic-green` | `#05df72` | 窗口交通灯 |
| `--photo-scrim` | `rgba(0, 0, 0, 0.4)` | 黑白照片压暗层 |

**深色模式 Token（`html[data-theme="dark"]`）**：

| Token | 值 |
|:------|:------|
| `--background` | `#141110` |
| `--foreground` | `#eae8e6` |
| `--muted` | `#211e1c` |
| `--muted-foreground` | `#a5a09c` |
| `--border` | `#ffffff1a` |
| `--primary` | `#f3f2f1` |
| `--primary-foreground` | `#2c2826` |
| `--highlight` | `#2a1e1d` |
| `--highlight-foreground` | `#f3ece7` |
| `--tip-secondary` | `#795f5d` |
| `--tip-secondary-border` | `#a4847f` |
| `--tip-muted` | `#f0edea` |

**签名渐变**：

```css
/* 首屏天空（图片层之下的兜底渐变） */
background: linear-gradient(180deg, #2388e7 0%, #339bf1 45%, #5bc5f6 100%);

/* 半调点阵云（无图片时的纯 CSS 兜底） */
background-image: radial-gradient(circle at 50% 50%, rgba(255,255,255,.85) 0 1.2px, transparent 1.6px);
background-size: 6px 6px;

/* 照片顶部羽化 */
mask-image: linear-gradient(to bottom, transparent 0%, rgba(0,0,0,.12) 3%, rgba(0,0,0,.35) 7%,
  rgba(0,0,0,.65) 12%, rgba(0,0,0,.88) 16%, #000 20%, #000 100%);
```

### 字体系统

**字体配对**：

- **展示 / UI 字体**：`ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif` — 源站营销页实测渲染栈（其可变字体仅用于产品内 UI，营销页不加载 webfont）。气质：中性、零加载、跨平台一致。
- **等宽字体**：`ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace` — 用于版本徽章、终端日志、工具调用名、平台按钮、时间戳。

**字号阶梯与用法**（全部为实测计算值）：

| 元素 | 尺寸 | 字体 | 字重 | 行高 | 字距 | 备注 |
|:--------|:-----|:-----|:-------|:---------|:------|
| Hero 主标题 | 36px（<640px 为 `min(1.875rem, calc(7.4vw - 2.5px))`） | sans | 600 | 40px | -0.9px | 白色，两行，第二行乱码轮换 |
| 照片 CTA 标题 | 36px | sans | 700 | 40px | -0.9px | 白色居中 |
| 区块标题 / 证言引言 / Logo 墙标题 | 24px | sans | 600 | 32px | -0.6px | `tracking-tight` |
| 卡片标题（更新日志 H3） | 16px | sans | 600 | 24px | normal | 两行截断，悬停 opacity .7 |
| 正文说明 | 16px | sans | 400 | 24px | normal | 颜色 `--muted-foreground` |
| 公告条 | 15px | sans | 500 | 18.75px | normal | 白色，居中 |
| 导航链接 / 按钮 / 页脚链接 / 文字链接 | 14px | sans | 400–600 | 20px | normal | 按钮字重 500（导航）/ 600（Hero CTA）/ 700（照片 CTA） |
| 斜体引言 | 14px | sans | 400 | 24px | normal | `font-style: italic`，下划线色为 `--border` |
| 署名 / 日期 / 标签 | 12px | sans | 400–500 | 16–20px | normal | 颜色 `--muted-foreground` |
| 终端日志 / 等宽正文 | 12px | mono | 400 | 18.4px | normal | 颜色 `--muted-foreground` |
| 版本徽章 | 12px | mono | 400 | 16px | 0.6px | `uppercase` |
| 工具调用名 | 9px | mono | 400 | 13.3px | normal | 颜色 `--muted-foreground` |
| 时间戳 | 8px | mono | 400 | 10.7px | normal | `tabular-nums` |

### 间距与布局

- **区块间距**：特性演示区 `py-12 sm:py-16`（48 / 64px）；更新日志 `py-16 sm:py-24`（64 / 96px）；证言区 `py-24 sm:py-32`（96 / 128px）；页脚 `pt-16 pb-12`（64 / 48px）；Hero 文案列 `pt-20 sm:pt-24`（80 / 96px）；Logo 墙 `pt-6 pb-16`（24 / 64px）。
- **容器宽度**：导航与照片 CTA `1280px`（左右 32px）；更新日志 / 证言 / 页脚 `1152px`；特性演示区 `768px`；Hero 文案列 `576px`（左右 32px）；Logo 墙 `672px`；应用窗口 `1920px` 上限（左右 32px）。
- **网格间隙**：`gap-6`（24px，演示区纵向）、`gap-4`（16px，Logo 墙 / 轮播 / 页脚列）、`gap-x-16 gap-y-24`（证言，≥1024px `gap-x-24`）、`gap-2`（平台按钮）。
- **常见间距阶梯**：`4 / 6 / 8 / 12 / 16 / 24 / 32 / 40 / 48 / 64 / 96 / 128`（px）。
- **非对称模式**：Hero 内文案列左对齐但整体居中（`max-w-xl mx-auto`），CTA 与引言在 `sm` 起并排为 2 列；演示区标题与说明左对齐、演示框通栏。

### 边框、表面与阴影

**圆角策略**：按钮与输入 `6px`；对话气泡 `8px`；演示框与应用窗口 `12px`；徽章 `2px`；更新日志卡片 `0`；头像与状态点 `9999px`。刻意保留"直角卡片 + 圆角按钮"的对比。

**边框**：全页唯一规格 `1px solid var(--border)`；悬停时边框可变为 `color-mix(in oklab, var(--foreground) 30%, transparent)`；头像另有 `1px solid var(--border)` 或 `0 0 0 1px rgba(0,0,0,.1)` 描边。

**阴影系统**：

| Token | 值 | 用法 |
|:------|:------|:------|
| `--shadow-cta` | `0 10px 15px -3px rgba(0,0,0,.1), 0 4px 6px -4px rgba(0,0,0,.1)` | 照片 CTA 上的白底按钮 |
| `--ring-avatar` | `0 0 0 1px rgba(0,0,0,.1)` | 协作头像描边 |
| `--ring-presence` | `0 0 0 2px var(--background)` | 在线状态点白环 |
| `--ring-traffic` | `inset 0 0 0 .5px rgba(0,0,0,.28)` | 窗口交通灯内描边 |

**纹理与图案**：首屏半调点阵云（图片层，或 `radial-gradient` 点阵兜底）；照片顶部羽化 mask；照片左右 `96px` 白→透明渐隐（≥1280px）；导航横向滚动边缘遮罩（`mask-composite: intersect`）。

---

## 组件样式与交互

### 按钮

**主按钮（暖黑）**：
- 背景 `--foreground`，文字 `--background`；`14px/500–600`；圆角 `6px`；高度 32px（导航）/ 40px（Hero CTA）。
- 悬停：背景变为 `color-mix(in oklab, var(--foreground) 90%, transparent)`（150ms）。
- 聚焦：`focus-visible` 双环 —— `box-shadow: 0 0 0 2px var(--background), 0 0 0 4px color-mix(in oklab, var(--foreground) 35%, transparent)`。
- 激活：**无额外变化**（实测所有按钮 `:active` 无缩放/变暗）。

**反白按钮（照片/天空上）**：
- 背景 `#ffffff`，文字 `--foreground`；高度 40px；圆角 `6px`；悬停背景 `rgba(255,255,255,.9)`；照片上的那颗带 `--shadow-cta`。
- 图标互换变体：按钮内叠放两枚图标，悬停时 A 图标 `opacity 1→0` + `translateY 0→-8px`，B 图标 `opacity 0→1` + `translateY 8px→0`（200ms）。

**描边按钮**：
- 背景 `--background`，`1px solid var(--border)`，文字 `--foreground`，圆角 `6px`，高度 36px；悬停背景 `--muted`；等宽变体用于平台按钮。

**禁用态**：按 Token 推导（源站无禁用实例）——`opacity: .4` + `pointer-events: none`。

### 卡片

- **演示框**：`aspect-video`（16:9）+ `overflow:hidden` + `rounded-xl`（12px）+ `1px solid var(--border)` + 白底；内部可分侧栏（`--muted` 底 + 右侧 1px 边）与主区。
- **更新日志卡片**：直角 + `1px solid var(--border)` + 白底 + `padding: 24px`；悬停边框变 `foreground/30`，标题 `opacity .7`（150ms）；移动端 `w-[min(82vw,24rem)]`，`md` 起自适应。
- **证言卡片**：无边框无底色；24px/600 引言 + 头像（40px 圆 + 1px 边）+ 姓名 + 职位（单行截断）；悬停署名行 `opacity .7`（150ms）。
- **对话气泡**：用户消息 `--highlight` 底 + `8px` 圆角 + `padding: 8px 12px`，最大宽度 92% 且靠右；Agent 消息为无底色的图标 + 名称 + 正文行；工具调用行为 `9px` 等宽小字。

### 输入框

源站无表单控件，以下为按同一套 Token 推导的规范（**推断**）：
- 背景 `--background`，`1px solid var(--border)`，圆角 `6px`，高度 36px，`padding: 0 12px`，文字 `14px/20px`，占位符颜色 `--muted-foreground`。
- 悬停：边框 `foreground/30`；聚焦：边框 `--foreground` + 双环（与按钮一致）；禁用：`--muted` 底 + `opacity .5`。

### 导航

- 左侧 36×36 logo（`rounded-lg`，像素位图）；中部链接区可横向滚动并带 scroll-timeline 边缘遮罩；右侧链接 14px（`--foreground` 70% → 悬停 100%）。
- 移动端：链接区隐藏，保留 logo 与主按钮（源站行为，类名 `hidden md:flex`）。

### 徽章 / 标签

- 版本徽章：`font-mono` + `12px` + `uppercase` + `letter-spacing: .6px` + `padding: 2px 4px` + `border-radius: 2px` + `--tip-secondary` 底 + `--tip-secondary-border` 边 + `--tip-muted` 字。
- 在线状态点：8px 圆 + `--presence` + `0 0 0 2px var(--background)`，绝对定位在头像右下。
- 成功状态文字：`--positive`，`11–12px`，配 `✓` 图标。

### 页脚

- `--muted` 底 + 顶部 1px 边；4 列链接（14px/20px，`--foreground`，悬停变 70%）；底部资质行 14px `--muted-foreground`，`gap-x-4`；示例数据：`测试备案号 00000000000000`。

---

## "大胆要素"（签名元素）

1. **半调点阵云天空首屏**：通栏天空层 + 白色标题直接压图；云为抖动点阵而非柔和渐变。实现：线性渐变天空 + 若干 `radial-gradient` 点阵云块（`mask-image` 椭圆渐隐），也可用 `object-cover` 通栏图片替换。
2. **像素位图字标**：`bg-current` + `mask-image` 位图 + `mask-size: contain`，颜色随文字色翻转；父容器 `aspect-ratio: 496/76`。
3. **标题乱码解码轮换**：第二行短语循环（≈3s 周期），切换时 ≈0.6s 逐字符随机字符（`a–z` 与 `.`，空格保留）从左向右锁定；`opacity` 恒为 1。
4. **云加载点阵**：36 个 1–2px SVG 圆点排成斜向点阵，`916.667ms` 无限循环，逐点 30ms 相位差形成对角波浪；关键帧 `scale 0 → 1.08 → 0.88 → 0.78 → 0.72`，`opacity 0 → 1 → .58 → .2 → 0`。
5. **16:9 演示框里的脚本化循环演示**：状态胶囊与终端面板以 500ms 淡入 + 上移（4px / 8px）+ `blur(4px)→0` 揭示，≈6.7s 循环；列表行 180ms 错峰淡入 + 4px 上移；对话正文用 mask 文本揭示（300ms）。
6. **等宽大写暖棕徽章**：2px 圆角、0.6px 字距、`#7d5e59` 文字的版本号徽章。
7. **黑白纪实照片 + 顶部羽化遮罩收尾**：`mask-image` 0→20% 渐显 + `bg-black/40` + 左右渐隐 + 36px/700 白字。
8. **图标竖向互换的 CTA 按钮**：两枚图标在 8px 位移内交叉淡入淡出。
9. **导航 scroll-timeline 边缘遮罩**：`animation-timeline: scroll(self inline)` 驱动两侧 1.5rem 渐隐遮罩。

---

## 效果与动画

**运动哲学**：动效是"产品演示的节拍器"而非装饰。缓动只用两类：颜色类 150ms `cubic-bezier(.4,0,.2,1)`，位移/揭示类 200–500ms 减速曲线（`cubic-bezier(0,0,.2,1)` 或 `cubic-bezier(.2,0,0,1)`）。没有弹簧、没有回弹、没有位移超过 16px 的入场。

**交互状态矩阵**（逐项实测）：

| 组件 | Hover | Focus | Active | 时长 / 缓动 |
|:------|:------|:------|:-------|:----------|
| 公告条（整条链接） | 背景 `--foreground` → 90% | 默认 outline | 无变化 | 150ms |
| 导航文字链接 | 颜色 70% → 100% | outline `2px solid #413030` | 无变化 | 150ms |
| 导航主按钮 | 背景 → 90% | 双环（offset 2px + 35% 前景色） | 无变化 | 150ms |
| Hero CTA（白底） | 背景 `#fff` → 90% | 双环 | 无变化 | 150ms |
| 带箭头文字链接 | 下划线色 `--border` → `--foreground`；箭头 `translateX 0 → 4px` | outline | 无变化 | 150ms / 200ms |
| 描边按钮 | 背景 `--background` → `--muted` | 双环 | 无变化 | 150ms |
| 更新日志卡片 | 边框 → `foreground/30`；标题 `opacity 1 → .7` | outline | 无变化 | 150ms |
| 照片 CTA 按钮 | 双图标竖向互换（±8px + 交叉淡入） | 双环 | 无变化 | 200ms |
| 页脚链接 | 颜色 100% → 70%（变淡） | outline | 无变化 | 150ms |
| 证言卡片 | 署名行 `opacity 1 → .7` | outline | 无变化 | 150ms |
| 协作头像 | `z-index → 10`；tooltip `opacity 0 → 1` + 上移 4px | `z-index: 10` + 双环 | 无变化 | 150ms |

**入场与滚动驱动**：

- Hero H1 加载淡入：`opacity 0 → 1`，500ms `cubic-bezier(0,0,.2,1)`，hydration 后自动开始；同屏其他元素无入场（实测）。
- 证言卡片错峰入场：初始 `opacity 0` + `translateY 16px`；每张 500ms `cubic-bezier(0,0,.2,1)`；相邻卡片错峰 ≈60–65ms（源站实测 5 张 1.16s 全部到位，模板示例为 4 张）；触发方式为进入视口后挂载（IntersectionObserver 等价）。
- 演示脚本揭示：500ms `cubic-bezier(.2,0,0,1)`，`opacity` + `translateY 4px/8px` + `blur(4px) → 0`；列表行 300ms + 180ms 错峰。
- 滚动驱动仅 1 处：导航横向滚动遮罩（`animation-timeline: scroll(self inline)`，linear，1 次，`--top-nav-scroll-mask-l-from/r-from` 在 `100%` 与 `calc(100% - 1.5rem)` 间变化）。**无视差**（Hero 背景图 `transform: none`，1:1 随滚动）。

**持续与签名动效**：

- 标题乱码解码轮换：周期 ≈3.0s（实测 2.84–3.28s），单次解码 ≈0.6s；随机字符集 `a–z` + `.`；从左向右锁定（实测采样 + 细节推断）。
- 云加载点阵：2 组 × 36 点，916.667ms `cubic-bezier(.333,0,.667,1)` infinite，30ms 相位差，`transform-box: fill-box`。
- 云沙箱演示循环：≈6.7s（淡入 0.5s → 保持 ≈4.4s → 淡出 0.5s → 隐藏 ≈1.3s）。
- Agent 对话演示循环：消息 `visibility` 翻转 + 300ms 淡入 + mask 文本揭示，周期 ≈5.4–6.3s。
- 更新日志轮播：CSS scroll-snap，**无自动播放**。

**过渡默认**：

- 标准：`transition: color, background-color, border-color, text-decoration-color .15s cubic-bezier(.4,0,.2,1)`
- 位移：`transition: transform, translate, scale, rotate .2s cubic-bezier(.4,0,.2,1)`
- 揭示：`transition: opacity, filter, translate .5s cubic-bezier(.2,0,0,1)`

**关键帧动画**：

```css
@keyframes cloud-loader-dot-shimmer {
  0%      { opacity: 0;    transform: scale(0); }
  10.91%  { opacity: 1;    transform: scale(1.08); }
  25.45%  { opacity: .58;  transform: scale(.88); }
  41.82%  { opacity: .2;   transform: scale(.78); }
  56.36%  { opacity: 0;    transform: scale(.72); }
  100%    { opacity: 0;    transform: scale(.72); }
}
.cloud-loader-dot { transform-box: fill-box; transform-origin: center; }
.cloud-loader-dot.is-loading {
  animation: cloud-loader-dot-shimmer 916.667ms cubic-bezier(.333,0,.667,1) infinite;
  will-change: opacity, transform;
}

@keyframes top-nav-scroll-mask-x {
  0%, 100% { --nav-mask-l-from: 100%; }
  10%, 90% { --nav-mask-l-from: calc(100% - 1.5rem); --nav-mask-r-from: calc(100% - 1.5rem); }
}
```

**降级**：`prefers-reduced-motion: reduce` 下 —— 标题乱码轮换停止（直接显示静态短语）、云加载点阵 `animation: none; opacity: 1; transform: none`、演示脚本停在最终态、证言卡片 `translateY 0`、H1 `opacity: 1; transition: none`；实测该模式下页面 **0 个元素发生变化**（仅导航 scroll-timeline 遮罩保留，属无障碍中性）。

---

## 响应式策略

**断点哲学**：以内容宽度而非设备型号为界 —— 窄屏优先保证"标题不折行、演示框不变形、卡片可横向滑动"，宽屏逐步放开列数与留白。断点：`640px / 768px / 1024px / 1280px`（以下规则由源站 CSS 类名前缀归纳，**未做移动端视口实测**，标为推断）。

- **Hero**：标题 `<640px` 为 `min(1.875rem, calc(7.4vw - 2.5px))`，`≥640px` 固定 36px；文案列内边距 16px → 32px、上内边距 80px → 96px；CTA 与引言在 `≥640px` 并排为 2 列，窄屏堆叠。
- **导航**：链接区 `hidden md:flex`，窄屏仅保留 logo 与主按钮。
- **Logo 墙**：始终 4 列，`gap` 16px → 24px，单元格高度 32px → 40px。
- **特性演示区**：`py` 48px → 64px，左右内边距 16 → 24 → 32px；16:9 演示框随容器等比缩放。
- **证言区**：单列 → `≥768px` 2 列（`gap-x` 64px → `≥1024px` 96px）。
- **更新日志轮播**：卡片 `w-[min(82vw,24rem)]` 横向 snap 滑动 → `≥768px` 自适应 3 列。
- **照片 CTA**：高度 384px → `≥640px` 512px；左右渐隐仅 `≥1280px` 显示。
- **页脚**：2 列 → `≥768px` 4 列（`gap-x` 32px → `≥1024px` 48px）。
- **关键适配**：标题字号用 `min()` + `vw` 夹取；间距按 8 的倍数递减；装饰性渐隐在窄屏隐藏。

---

## 可访问性与最佳实践

**色彩对比**（实测计算）：

| 组合 | 对比度 | 结论 |
|:--|:--|:--|
| `#2c2826` on `#ffffff` | 14.6:1 | AAA |
| `#756f6c` on `#ffffff` | 4.95:1 | AA（正文） |
| `#7d5e59` on `#f8f7f6` | 5.43:1 | AA |
| `#ffffff` on `#2388e7` | 3.65:1 | 仅达大字号 AA（36px 标题可用） |
| `#ffffff` on `#339bf1` | 2.96:1 | **不足 3:1** —— 白色标题应压在天空上部深色区，或在图片上叠加轻微暗化 |
| `#2c2826` on `#5bc5f6` | 7.48:1 | AAA（引言用暖黑压在浅蓝区） |
| `#16a249` on `#ffffff` | 3.33:1 | 11–12px 状态文字**不足 4.5:1**，建议加深或仅用于图标 |
| `#eae8e6` on `#ffffff` | 1.22:1 | 纯装饰边框，不承载信息 |

**聚焦状态**：按钮与可交互控件使用 `focus-visible` 双环（`0 0 0 2px var(--background)` + `0 0 0 4px foreground/35`）；文字链接保留浏览器默认 outline（`2px solid #413030`）。**不要**用 `outline: none` 移除链接焦点环。

**触控目标**：导航链接与文字链接行高仅 20px，低于 44px 推荐值 —— 移动端应为链接增加上下内边距（≥44px 命中区）；按钮高度 32/36/40px 偏小，主操作建议 40px 以上。

**运动**：全量 `prefers-reduced-motion` 降级（见"效果与动画 → 降级"）；所有 `:hover` 效果包裹在 `@media (hover: hover)` 内，触屏不触发悬停态。

**语义**：Logo 墙标题同时提供 `sr-only` 副本与可见文本；轮播卡片使用 `snap-start` 并保持键盘可聚焦；装饰性图片使用空 `alt`（`alt=""`），信息性图片提供描述。

---

## 实现说明

- **组件结构**：单文件 HTML + 原生 CSS + 原生 JS，零构建依赖。区块顺序：公告条 → 导航 → Hero → Logo 墙 → 4 个特性演示区 → 证言 → 更新日志 → 照片 CTA → 组件库展示区 → 页脚。
- **CSS 自定义属性**：`:root` 落地全部色彩 / 圆角 / 阴影 / 字体 / 动效 Token；`html[data-theme="dark"]` 覆盖同名 Token 实现深浅翻转；组件样式只引用变量，禁止散落硬编码色值。
- **字体加载**：不加载 webfont。展示/UI 使用 `ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif`；等宽使用 `ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace`。
- **动画库**：不使用第三方库。乱码解码用 `requestAnimationFrame` + 定时器；证言入场用 `IntersectionObserver`；点阵加载器与演示循环用 CSS animation + 轻量状态机；导航遮罩用 `animation-timeline: scroll(self inline)`（不支持时退化为静态渐隐）。
- **图片**：收尾黑白照片与头像使用 `text_to_image` 生成图（URL-encode prompt）；首屏天空为纯 CSS（渐变 + 点阵云），应用窗口与移动端 mockup 一律用 DOM 搭建；图片需确认生成就绪（解析 JPEG SOF 宽高，横向比例即就绪；未就绪时回退到已就绪图片并以不同 `object-position` 裁切区分）。
- **合规**：全部文案、名称、版本号、头像与徽标均为测试数据；页脚资质行统一写 `测试备案号 00000000000000`；不得出现源站品牌名、产品名、模型名、真实公司标识或原文营销文案。
