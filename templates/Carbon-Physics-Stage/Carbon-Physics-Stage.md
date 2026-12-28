# Carbon Physics Stage

> 来源：https://t3.codes/ （仅作风格来源注记）
> 示例文案与名称均为测试数据。本文用于复刻一种"纯黑画布 + 单色高对比 + 物理图标块 + 滚动驱动装配图"的产品落地页设计语言，不包含源站品牌名、logo、标语、真实产品/模型名、第三方商标或资质编号。

## 基本信息

| 属性 | 值 |
|:--|:--|
| 风格ID | `carbon-physics-stage` |
| 显示名称 | Carbon Physics Stage |
| 模式 | Dark（纯黑单模式；源站 `color-scheme: dark`，无浅色变体） |
| 字体类型 | sans-serif（Inter Variable / 系统无衬线）＋ 等宽副字体 |
| 描述 | 纯黑画布上的单色高对比产品舞台：86–178px 负字距大标题、唯一电光蓝 CTA、可拖拽物理图标块、滚动驱动"接力装配"图与倾斜卡片墙。 |

## 布局创意 (Layout Ideas)

### Hero（1440×1010 缩放舞台）

整屏是一张固定 1440×1010 的设计稿，用 `--u: min(.0695vw, 1px)` 等比缩放（1440 视口时 `--u = 1px`，更宽不再放大）。左栏绝对定位在 `left: 50% − 604px / top: 52px`：三行大标题（每行独立 `span`，`width: max-content`，`text-wrap: balance`）、18px 次级段落（关键词用 `<strong>` 提亮）、按钮组（主按钮独占一行、三个次按钮三列）、奖项区（左右月桂 + 38px 标题 + 17px 来源链接）与一句居中引言。右侧是两台倾斜设备模型：桌面窗口 `1040px / rotate −4°`、手机 `286px / rotate 6.5°`，二者互相压叠；六枚圆角 25% 的图标块散落在设备四周（尺寸 62–162px，旋转 −14°~+15°），入场后可被鼠标抓起、抛出、碰撞。

### 工具行（BYO）

`clamp(64px, 12.4vw, 184px)` 的两行巨型标题，字距 `-0.06em`、行高 `0.86`，第二行 `margin-left: 1.32em` 制造错位。下方一行 `justify-content: space-between` 的六枚图标块，尺寸 84–128px、旋转 −11°~+10°、`margin-top` 交错（18/74/8/52/0/44px）形成波浪；每枚下方是 15px 名称 + 12px 等宽命令行。

### 接力装配（Relay）

桌面端是一个 `120px + stage + 230vh` 的滚动轨道，`.stage` 以 `top: (100vh + 60px − stage) / 2` 粘性钉住。三条泳道（`border-top: 1px` 分隔 + 108px 标签列），中心是一张 Prompt 卡（占 5 列），五条 1.5px 连线与五张任务卡按各自的 `data-from/data-to` 区间依次"生长"和旋入；滚动进度写入 `--scrolled` / `--p`，所有位移、缩放、旋转、透明度都由 `calc()` 表达式驱动。移动端退化为堆叠面板 + 2px 连接线，逐元素进度。

### 手机墙（Phones）

标题左移 13%；下方是全出血（`margin-inline: -gutter`）的四台手机，错位 `margin-top: 64 / −20 / 120 / 10px`、旋转 −7°/3°/−3°/5.5°，第四台 `column-reverse` 把图注放到上方。一张半透明浮层通知卡（圆角 `7% / 22%`）以 `rotate −5°` 压在手机群左下。三条不同字号（27px / 15px / 19px）的引言横向排开。≤1000px 时手机行变成横向 snap 滚动，右侧 64px 渐隐遮罩。

### 长引用（Praise）

`clamp(31px, 4.75vw, 68px)` 的整段引用，未高亮部分 `#7d7d82`，关键词用 `<b>` 提亮为 `#f5f5f5`；句中内嵌三组行内图标（`0.92em` 图标块互相叠压 `margin-right: −0.2em`，各自旋转），进入视口后逐枚过冲入场。

### 倾斜推文墙（Wall）

`clamp(40px, 6.4vw, 94px)` 标题限宽 `11em`、左移 8%；四列网格 `1.1fr 1.25fr 1fr 0.95fr`、`gap 40px`，列 `margin-top` 为 `40 / 72 / 0 / −56px` 形成错落；列内 52px 间距，推文字号分 S(14px) / M(17px) / L(30px) 三档并各自旋转 1.5°/−2°/1°。

### 分叉（Fork）

`1.15fr 1fr` 两列、`gap 90px`：一列是 31px 大引言（`rotate −2°`），另一列是 62px 标题、21px 引导段、说明段与一枚 `rotate −1.5°` 的描边按钮。

### 终局 CTA

`clamp(38px, 7.2vw, 106px)` 两行标题（第二行 `margin-left: 0.9em`）+ 按钮组；右下角绝对定位 520×230 的图标块堆，六枚按 `--x/--y/--s/--r` 摆放（其中一枚旋转 68°）。

### 页脚

1px 顶边、`padding: 40px 0 32px`；左侧 13px `#737373` 品牌行，右侧 13px 链接组（`gap 20px`，右对齐可换行）。

---

## 完整提示词 (Full Prompt)

# 设计风格：Carbon Physics Stage

## 设计哲学

### 核心原则

1. **黑是画布，不是氛围**：背景是 `#000`，不是深灰、不是渐变。所有层次只靠 1px 半透明描边（8% / 14% 白）与极少量抬升底色（`#0a0a0a` / `#0d0d0d` / `#111`）表达，不用阴影堆叠、不用发光。
2. **字即图形**：标题字号按视口线性放大到 178px，字距 `-0.045em ~ -0.06em`，行高 `0.86 ~ 1`，第二行统一向右错位 `0.7em ~ 1.32em`，让文字本身成为版面结构。
3. **一个强调色**：全站只有一个高饱和色（电光蓝 `#346bf1`）承担"可点击的主行动"；绿与琥珀只出现在状态语义（完成 / 待批准 / 星标）里。
4. **动效必须可解释**：入场代表"元素到位"，连线生长代表"任务被分发"，图标块下落代表"它们是真的东西"。运动与状态一一对应，不做无目的的漂浮或闪烁。
5. **物理是签名**：首屏图标块可以抓、可以抛、可以撞、会被标题字形和设备模型挡住；滚动离开顶部时它们受重力下落，回到顶部时弹回原位。
6. **产品界面用 DOM 搭**：设备模型、任务列表、Prompt 卡、通知卡全部用 HTML/CSS 构建，不依赖截图，因此天然可换文案、可换主题色、可响应式。

### 视觉气质

**情感关键词**：

- *克制的高对比* — 纯黑底 + 近白文字，正文与标题的对比度接近极限，力量来自留白与字号，而非色彩。
- *精密仪器感* — 1px 描边、等宽小字标签、`text-wrap: balance`、状态标签的语义配色，像一台被校准过的设备。
- *可把玩* — 图标块与倾斜卡片带着 ±10° 的随机旋转，鼠标可以抓起来扔出去，页面允许"玩"。
- *夜间优先* — 没有浅色模式；所有表面都是黑的，只有描边和文字发光。

**此设计不是什么**：

- 不是玻璃拟态（除一张浮层通知卡外，没有模糊与半透明堆叠）
- 不是霓虹 / 赛博朋克（没有辉光、没有故障、没有渐变文字）
- 不是企业 SaaS 蓝紫渐变（只有一个平涂蓝按钮）
- 不是卡片堆砌的信息流（卡片只出现在"任务 / 面板 / 推文"这三类语义上）

### 此风格的 DNA

#### 1. 纯黑 + 单蓝

`--bg: #000`，`--cta: #346bf1`。截图里唯一的大面积彩色就是主按钮与图标块里的小图形。

#### 2. 1440×1010 缩放舞台

Hero 的所有子元素都用 `--u` 单位定位，1440 视口时 1 单位 = 1px，窄屏整体等比缩小，保证构图在任何宽度下都不走形。

#### 3. 可拖拽物理图标块

六枚 25% 圆角图标块，鼠标按下即抓取（`cursor: grab`），松开后按物理规则运动；在顶部弹簧归位，滚动后受重力下落并与标题字形、按钮、设备模型碰撞。

#### 4. 巨型负字距标题 + 错位第二行

所有 h1/h2 统一 `font-weight: 600; letter-spacing: −0.045em; line-height: 1; text-wrap: balance`，多行标题的第二行固定右移（`1.32em / 0.9em / 0.7em`）。

#### 5. 滚动驱动"接力装配"图

粘性舞台 + 变量驱动 CSS：连线 `scale` 生长、任务卡从 `-70px / 7°` 旋入、中心 Prompt 卡从 `1.62×` 缩回 `1×`，全部由 `--p` 一个变量表达。

#### 6. 行内图标栈

引用句中嵌入 `0.92em` 图标块，负 `margin-right` 互相叠压，逐枚 60ms 错峰、带过冲（`cubic-bezier(.3,1.35,.5,1)`）入场。

#### 7. 倾斜一切卡片

推文、图标块、通知卡、按钮都带 `rotate: var(--r)`（−21° ~ +19°），用"手摆"的轻微失衡对抗纯黑版面的冷峻。

#### 8. 状态语义色

完成态卡片描边 `#2c6b43` + 标题 `#4ade80`；待批准 `#e8a127`；连线 `#5a5a60`。颜色只承担语义，不做装饰。

---

## 设计 Token 系统（DNA）

### 色彩策略

**色彩聚焦**：黑 / 灰阶承担 95% 的画面；唯一强调色是电光蓝，只用于主按钮、发送按钮与焦点环；绿与琥珀只用于状态。**没有渐变**（实测：标题、按钮、卡片均无 `background-image`，截图中"标题逐行变暗"为图像缩放造成的错觉，计算样式与像素采样确认标题为纯色 `#f5f5f5`）。

| Token | 值 | 用法与上下文 |
|:--|:--|:--|
| `--bg` | `#000000` | 页面背景、Hero 舞台底 |
| `--bg-elev` | `#0a0a0a` | 抬升表面（预留） |
| `--bg-card` | `#0d0d0d` | 卡片、下拉菜单底 |
| `--tile` | `#111111` | 图标块底（Hero / BYO / CTA） |
| `--tile-2` | `#1d1d1f` | 装配图任务卡内的图标块底 |
| `--panel` | `#0e0e0f` | Prompt 卡、移动端面板底 |
| `--chip` | `#232326` | 行内 chip 底 |
| `--fg` | `#f5f5f5` | 标题、正文、强调词 |
| `--fg-muted` | `#a3a3a3` | 次级文字、导航链接、角色行 |
| `--fg-dim` | `#737373` | 页脚品牌行、eyebrow |
| `--fg-faint` | `#525252` | 最弱文字（预留） |
| `--quote-dim` | `#7d7d82` | 长引用中未高亮的文字 |
| `--border` | `#ffffff14`（`rgba(255,255,255,.08)`） | 泳道分隔线、页脚顶边、导航滚动底边 |
| `--border-strong` | `#ffffff24`（`rgba(255,255,255,.14)`） | 按钮、图标块、任务卡、菜单描边 |
| `--hover-fill` | `#ffffff0f` | 次按钮悬停底（CTA 区） |
| `--hover-border` | `#ffffff3d` | 次按钮悬停描边 |
| `--cta` | `oklch(57.1% .21 264)` = `#346bf1` | 主按钮、发送按钮 |
| `--cta-hover` | `oklch(62% .2 264)` = `#457cfd` | 主按钮悬停 |
| `--accent` | `oklch(.68 .17 264)` = `#6193ff` | `:focus-visible` 焦点环 |
| `--ok` | `oklch(72% .16 150)` = `#4ac06c` | 勾选图标、完成态 |
| `--ok-strong` | `#4ade80` | 完成态卡片标题 |
| `--ok-border` | `#2c6b43` | 完成态卡片描边 |
| `--warn` | `oklch(76% .15 75)` = `#e8a127` | 星标图标、待批准状态 |
| `--wire` | `#5a5a60` | 装配图连线 |
| `--bezel-1` / `--bezel-2` | `#3d3d40` / `#161617` | 手机边框双层内描边 |

**签名渐变**：无（刻意不使用渐变）。

### 字体系统

**字体配对**：

- **展示 / UI / 正文**：`-apple-system, BlinkMacSystemFont, "Inter Variable", "Inter", "Segoe UI", system-ui, sans-serif` — macOS 落到 SF，Windows 落到 Inter，字重只用 400 / 500 / 600。
- **等宽**：`ui-monospace, "SF Mono", "SFMono-Regular", Menlo, Consolas, "Liberation Mono", monospace` — 只用于命令行片段与 eyebrow 标签。

**字号阶梯与用法**（1440×900 视口实测值）：

| 元素 | 尺寸 | 字体 | 字重 | 字距 | 备注 |
|:--|:--|:--|:--|:--|:--|
| BYO h2 | `clamp(64px, 12.4vw, 184px)` → `178.56px` | sans | 600 | `-0.06em` | 行高 `0.86`，第二行 `margin-left: 1.32em` |
| CTA h2 | `clamp(38px, 7.2vw, 106px)` → `103.68px` | sans | 600 | `-0.045em` | 行高 `1`，第二行 `margin-left: 0.9em` |
| Wall h2 | `clamp(40px, 6.4vw, 94px)` → `92.16px` | sans | 600 | `-0.045em` | 行高 `0.96`，限宽 `11em`，左移 `8%` |
| Relay h2 | `clamp(38px, min(6vw, 10.5vh), 88px)` → `86.4px` | sans | 600 | `-0.045em` | 第二行 `margin-left: 0.7em` |
| Hero h1 | `--u × 86` → `86px` | sans | 600 | `-0.045em`（`-3.87px`） | 行高 `1`，宽 `--u × 740` |
| Phones h2 | `clamp(38px, 5.4vw, 78px)` → `77.76px` | sans | 600 | `-0.045em` | 标题块 `margin-left: 13%` |
| Praise 引用 | `clamp(31px, 4.75vw, 68px)` → `68px` | sans | 600 | `-0.045em` | 行高 `1.14`，`text-wrap: pretty` |
| Fork h2 | `clamp(34px, 4.3vw, 62px)` → `61.92px` | sans | 600 | `-0.045em` | — |
| 奖项标题 | `38px` | sans | 600 | `-0.035em` | 行高 `1.05` |
| Fork 大引言 | `31px` | sans | 400 | `-0.008em` | 行高 `1.2`，`rotate −2°` |
| 推文 L / M / S | `30px` / `17px` / `14px` | sans | 400 | `-0.008em` | 行高 `1.12` / `1.35` / `1.45` |
| Hero 引言 | `22px` | sans | 500 | `-0.025em` | 行高 `1.25`，`white-space: pre-line` |
| Fork lead | `21px` | sans | 600 | `-0.02em` | — |
| 图注 figcaption | `19px` | sans | 600 | `-0.025em` | 行高 `1.2` |
| Hero 段落 | `18px` | sans | 400 | — | 行高 `1.5`，色 `--fg-muted` |
| 泳道标签 / 任务卡 / 正文 | `16px` | sans | 600 / 400 | `-0.015em` | 任务卡行高 `1.3` |
| 按钮 | `15px` | sans | 500（主 600） | `-0.01em` | 高 `48px` |
| 导航链接 / 星标 / 页脚 | `13px` | sans | 400 | `-0.01em` | — |
| 推文署名 | `13.5px` | sans | 400（姓名 600） | `-0.01em` | 行高 `1.3` |
| 命令行片段 | `12px` | mono | 400 | — | 色 `--fg-muted` |
| eyebrow | `11px` | mono | 500 | `0.14em` | 大写，色 `--fg-dim` |

### 间距与布局

- **容器宽度**：`1240px`；**页面 gutter**：`max(32px, (100vw − 1240px) / 2)`，≤900px 时 `20px`。
- **区块纵向间距**（实测）：BYO `24px / 72px`、Relay `120px`、Phones `130px`、Praise `190px`、Wall `110px`、Fork `190px`、CTA `margin-top 100px + padding-bottom 190px`、Footer `40px / 32px`。
- **网格间隙**：`4 / 6 / 7 / 8 / 9 / 10 / 12 / 14 / 18 / 20 / 24 / 40 / 52 / 56 / 90px`。
- **Hero 舞台**：`--u: min(.0695vw, 1px)`，高 `--u × 1010`；文案块 `top: --u×52`、`left: 50% − --u×604`、宽 `--u×740`；桌面模型 `top --u×318 / left 50% − --u×52 / 宽 --u×1040 / rotate −4°`；手机 `top --u×88 / left 50% + --u×372 / 宽 --u×286 / rotate 6.5°`。
- **Hero 图标块**（`left: 50% + --u×x`，`top: --u×y`，尺寸 `--u×s`）：
  | # | s | x | y | rot |
  |:--|:--|:--|:--|:--|
  | 1 | 162 | 104 | 16 | −14° |
  | 2 | 126 | 236 | 168 | 10° |
  | 3 | 74 | 606 | 32 | 15° |
  | 4 | 62 | −114 | 318 | −9° |
  | 5 | 70 | −116 | 640 | 12° |
  | 6 | 124 | 566 | 606 | −11° |
- **BYO 图标块**：尺寸 `128 / 96 / 84 / 112 / 92 / 120`，旋转 `−7° / 5° / −11° / 8° / −4° / 10°`，`margin-top` `18 / 74 / 8 / 52 / 0 / 44px`，行容器 `margin: 56px −8px 0 20px`。
- **Wall 列**：`1.1fr 1.25fr 1fr 0.95fr`，`gap 40px`，列 `margin-top` `40 / 72 / 0 / −56px`，列内 `gap 52px`。
- **Fork**：`1.15fr 1fr`，`gap 90px`。
- **Relay 网格**：行 `var(--phone) var(--computer) var(--computer)`（`clamp(190px,27vh,236px)` / `clamp(84px,13vh,112px)`），列 `116px repeat(9, minmax(0,1fr))`，`margin-top: clamp(24px,5vh,56px)`；中心卡 `grid-area: 1 / 2 / 2 / 7`，连线容器 `grid-area: 1 / 2 / 4 / 11`。
- **粘性轨道**：`section { height: calc(120px + var(--stage) + 230vh) }`，`.stage { position: sticky; top: calc((100vh + 60px − var(--stage)) / 2) }`。
- **非对称模式**：标题第二行错位、Wall 列 `margin-top` 交错、Phones 手机 `margin-top` 交错、图标块 `x` 坐标跨越中线（`−116 ~ +606`）。

### 边框、表面与阴影

**圆角策略**：小圆角 + 25% 图标块 + 胶囊。`4px`（焦点环）/ `6px`（菜单项）/ `8px`（`--radius-sm`、菜单）/ `10px`（按钮）/ `12px`（`--radius`、桌面模型）/ `16px`（`--radius-lg`、任务卡）/ `24px`（移动端面板）/ `26px`（Prompt 卡）/ `25%`（图标块）/ `99px`（灵动岛、状态胶囊）/ `7% / 22%`（浮层通知卡）。

**边框**：全站只有 `1px solid`；分隔线用 `--border`（8% 白），可交互与卡片用 `--border-strong`（14% 白），悬停升到 `#ffffff3d`（24% 白）。

**阴影系统**（几乎不用，黑色阴影只在黑底上"吃掉"边缘）：

| Token | 值 | 用法 |
|:--|:--|:--|
| `--shadow-tile` | `0 12px 32px −16px #000` | 图标块 |
| `--shadow-float` | `0 20px 50px −10px #000` | 浮层通知卡 |
| `--shadow-menu` | `0 12px 32px −16px rgba(0,0,0,.65)` | 语言下拉菜单 |
| `--shadow-phone` | `inset 0 0 0 .9cqw #3d3d40, inset 0 0 0 1.4cqw #161617, 0 24px 60px −12px rgba(0,0,0,.9)` | 手机模型 |
| `--ring` | `0 0 0 1px var(--border-strong)` | 桌面模型描边环 |

**纹理与图案**：无（纯黑、无噪点、无网格）。

---

## 组件样式与交互

### 按钮

**主按钮（`.dl-btn--main`）**：

- 背景 `--cta`（`#346bf1`），文字 `#fff`，描边透明，字重 600
- 尺寸：高 `48px`，`padding: 0 18px`，圆角 `10px`，图标 `15px`、与文字 `gap 9px`
- 悬停：背景 → `--cta-hover`（`#457cfd`）
- 激活：无变化
- 过渡：`background .16s, border-color .16s`

**次 / 描边按钮（`.dl-btn`）**：

- `1px solid var(--border-strong)`，文字 `--fg`，字重 500，同尺寸
- 悬停：`border-color → #ffffff3d` + `background → #ffffff0f`；**Hero 内**因 `.hero-copy .dl-btn:not(.dl-btn--main){background:#000}` 覆盖，悬停只有描边变化（实测）
- 禁用（模板补充）：`opacity .4; cursor: not-allowed; pointer-events: none`

**小号按钮（`.btn` / `.btn-ghost`）**：圆角 `8px`、`padding: 10px 18px`、`14px/500`；`.btn-primary` 悬停额外 `translateY(−1px)`、激活归零。

**按钮组（`.dl`）**：Hero 内 `grid-template-columns: repeat(3, auto)`，主按钮 `grid-column: 1 / −1`；≤480px 变两列，主按钮与源码按钮跨满整行。

### 卡片

- **任务卡（`li`）**：`1px solid var(--border-strong)`、底 `#111`、圆角 `16px`、`padding: 13px 18px`、`gap 14px`、`16px/1.3`；内含 44px 图标块（底 `#1d1d1f`、圆角 25%）。
- **完成态任务卡**：描边 `#2c6b43`、标题 `#4ade80`、描述回到 `--fg`。
- **移动端面板（`.panel`）**：底 `#0e0e0f`、圆角 `24px`、`padding: 18px 20px 20px`。
- **Prompt 卡（`.prompt-box`）**：底 `#0e0e0f`、圆角 `26px`、`padding: 24px 28px 18px`、`1px solid var(--border-strong)`。
- **浮层通知卡（`.live`）**：圆角 `7% / 22%`、`rotate −5°`、阴影 `--shadow-float`；源站为预渲染图片，模板用 `backdrop-filter: blur(18px)` + 半透明底重建（**实现选择**）。

### 输入框

Prompt 卡即输入框：正文 `clamp(20px, 2vw, 28px)` / 500 / `-0.035em` / 行高 `1.22`；行内 chip 底 `#232326`、圆角 `.26em`、`padding: 0 .32em 0 .24em`；底部工具条 `16px` muted、`gap 20px`、`margin-top 24px`，右侧模型名 + `44px` 圆形发送钮（`--cta`，白色箭头）。聚焦态由全局 `:focus-visible` 提供 2px `--accent` 描边环。

### 导航

- `position: sticky; top: 0; z-index: 50`；首页覆盖 `background: #000` 且无 `backdrop-filter`；内层 `max-width 1240px`、`padding: 12px 32px`、总高 `61px`。
- 滚动 `> 12px` 加 `.is-scrolled`：`border-bottom-color: transparent → var(--border)`，`transition: border-color .3s`。
- 品牌 = 图标（高 `1cap`）+ 名称（`16px/500`、`-0.025em`、`--fg-muted`）；悬停品牌变 `#fff`。
- 链接 `13px`、`padding: 0 10px`、`--fg-muted`，悬停变 `--fg`（`.18s`）。
- 星标徽章：高 `36px`、琥珀色星 + 600 数字 + 文案，`gap 7px`。
- 语言下拉：`<details>/<summary>`，触发器高 `36px`；菜单圆角 `8px`、底 `--bg-card`、`1px solid var(--border-strong)`、`padding 6px`、`min-width 200px`、`fade-in .18s`、阴影 `--shadow-menu`；项 `13px`、圆角 `6px`、悬停底 `#ffffff0a`；当前项显示 `--ok` 勾选；点击外部 / `Escape` / `focusout` 关闭。

### 徽章 / 标签

- 星标徽章（琥珀星 + 数字）
- 状态标签：`Approval`（`--warn`）/ `Input`（`--accent`）/ `Working`（`--accent`）/ `Done`（`--ok-strong`），13px、字重 500
- 行内 chip（Prompt 卡内，底 `#232326`）
- eyebrow：`11px` 等宽大写、`0.14em`、`--fg-dim`

### 设备模型

- **桌面窗口**：圆角 `12px` + `box-shadow: 0 0 0 1px var(--border-strong)`；侧栏（搜索框 + 任务行 + 状态点）+ 主区（面包屑 + 消息流）。
- **手机**：`border-radius: 17.5cqw`、`padding: 3.2cqw`、双层内描边（`.9cqw #3d3d40` / `1.4cqw #161617`）+ 外部投影；屏幕圆角 `14.3cqw`；灵动岛 `28cqw × 8.2cqw`、圆角 `99px`。

### 图标块（`.tile` / `.hero-float-card`）

`1px solid var(--border-strong)`、底 `#111`、圆角 `25%`、图标占 `54%–58%`（`object-fit: contain`）、`rotate: var(--r)`；Hero 内可拖拽（`cursor: grab` / `:active` 为 `grabbing`）。

### 推文（`.tweet`）

纵向 flex、`gap 12px`；正文 `font-size: var(--tweet-size, 15px)`、`line-height: var(--tweet-leading, 1.45)`、`-0.008em`、`text-wrap: balance`、`white-space: pre-line`；署名行 `13.5px/1.3`（35px 圆形头像 + 600 姓名 + `--fg-muted` 角色），**整卡悬停时角色行变 `--fg`**（`.16s`）。

### 页脚

`border-top: 1px solid var(--border)`、`padding: 40px 0 32px`；品牌行 `13px`、`--fg-dim`、`gap 10px`；链接组 `gap 20px`、右对齐可换行，`13px`、`--fg-muted`，悬停 `--fg`（`.2s`）。

---

## "大胆要素"（签名元素）

1. **纯黑画布 + 唯一电光蓝**：不用渐变、不用发光，只靠 1px 半透明描边分层；蓝色只出现在主行动上。
2. **1440×1010 缩放舞台**：`--u: min(.0695vw, 1px)` 让整屏 Hero 成为一张可等比缩放的设计稿。
3. **可拖拽物理图标块**：抓起、抛出、碰撞、翻滚；顶部弹簧归位，滚动后受重力下落，标题字形与设备模型都是碰撞体。
4. **巨型负字距标题 + 错位第二行**：`178px / −0.06em / 0.86`，第二行右移 `1.32em`。
5. **滚动驱动"接力装配"图**：粘性舞台 + `--p` 变量驱动连线生长、任务卡旋入、中心卡缩放。
6. **行内图标栈过冲入场**：引用句里的 `0.92em` 图标块互相叠压，60ms 错峰、`cubic-bezier(.3,1.35,.5,1)` 过冲。
7. **倾斜一切**：推文、图标块、通知卡、按钮都带 `rotate: var(--r)`（−21° ~ +19°）。
8. **状态语义色**：完成态描边 `#2c6b43` + 标题 `#4ade80`，待批准 `#e8a127`，连线 `#5a5a60`。

---

## 效果与动画

**运动哲学**：短促、可解释、几乎全是状态变化。入场用 `cubic-bezier(.2,.7,.2,1)`（快起慢收）；悬停只用 `.16s–.2s` 的颜色/描边变化；唯一的"物理"留给首屏图标块；滚动驱动只用 CSS 变量 + `calc()`，JS 只负责写变量。**全站没有无限循环动画**（实测）。

**交互状态矩阵**（实测）：

| 组件 | Hover | Focus | Active | 时长 / 缓动 |
|:--|:--|:--|:--|:--|
| 主按钮 | 背景 `#346bf1 → #457cfd` | 2px `#6193ff` 环，offset 2px | 无变化 | `background .16s, border-color .16s` |
| 次按钮（Hero） | 仅描边 `.14 → .24` 白 | 同上 | 无变化 | 同上 |
| 次按钮（CTA） | 描边 `.14 → .24` 白 + 底 `#ffffff0f` | 同上 | 无变化 | 同上 |
| 导航链接 / 星标 / 语言触发器 | `--fg-muted → --fg` | 同上 | 无变化 | `color .18s ease` |
| 品牌 | `--fg → #fff` | 同上 | 无变化 | `color .2s ease` |
| 奖项链接 | `--fg-muted → --fg` + 下划线（offset 3px） | 同上 | 无变化 | 无过渡 |
| 推文（整卡） | `.role` 由 `--fg-muted → --fg` | 同上 | 无变化 | `color .16s` |
| 引用署名 | `> span` 变 `--fg` + 下划线 | 同上 | 无变化 | 无过渡 |
| 页脚链接 | `--fg-muted → --fg` | 同上 | 无变化 | `color .2s ease` |
| 语言菜单 | 箭头 `rotate(180deg)`；菜单 `fade-in` | 同上 | — | `transform .18s` / `fade-in .18s` |
| 导航容器 | 滚动 `>12px`：底边 `transparent → --border` | — | — | `border-color .3s` |

**入场与滚动驱动**：

- **Hero 文本错峰入场**：`[data-rise]` 加载即播，`opacity 0→1` + `translateY(16px)→0`，`.7s cubic-bezier(.2,.7,.2,1)`，`fill-mode: both`；延迟 `0 / 90ms / 180ms / 240ms`（h1 / 段落 / 按钮组 / 奖项）。证据：时长与延迟**实测**，起始态**源码**。
- **图标块入场**：`mark-in`，`opacity 0→1` + `translateY(28px)→0` + `rotate(20deg)→0` + `scale(.6)→1`，`.9s cubic-bezier(.2,.7,.2,1)`，`fill-mode: both`。证据：时长/缓动**实测**，起始态**源码**。
- **语言菜单**：`fade-in`，`opacity 0→1` + `translateY(8px)→0`，`.18s ease`。证据：**实测**。
- **引用行内图标栈**：IntersectionObserver（`rootMargin: 0px 0px −18% 0px`）命中后加 `.is-in` 并 `unobserve`；初始 `opacity 0` / `translate 0 −0.9em`（68px 字号下实测 `−61.2px`）/ `rotate calc(var(--r) + 24deg)`（实测 13°/31°/19°/36°）→ 终态 `opacity 1` / `translate none` / `rotate var(--r)`；`translate .55s cubic-bezier(.3,1.35,.5,1)`（实测过冲 `+2.22px`）、`rotate .55s cubic-bezier(.3,1.2,.5,1)`（过冲 `−0.3°`）、`opacity .15s linear`；错峰 `60ms × (n−1)`；6 枚整体约 `.85s`。证据：**实测**。
- **导航滚动边框**：`scrollY > 12` → `.is-scrolled`。证据：**实测**。
- **接力装配（桌面 ≥1081px 且高 ≥700px）**：轨道 `120px + stage + 230vh`（实测 `2868px`），`.stage` 粘性 `top: (100vh + 60px − stage)/2`（实测 `141.1px`）；`--scrolled` 线性 0→1（实测 `0.1099 / 0.2602 / 0.5099 / 0.7597 / 0.91 / 1.0`）；泳道 `opacity: calc(var(--scrolled) * 7 − .9)`（实测 `0 / .9214 / 1`）；中心卡 `data-from 0 → to .22`，`translate: calc((1 − var(--p)) * 40px) calc((1 − var(--p)) * 34px)`、`scale: calc(1 + (1 − var(--p)) * .62)`、`rotate: calc((1 − var(--p)) * −1.5deg)`（实测 `p=.8747` → `5.01px 4.26px` / `1.0777` / `−0.188deg`）；五条连线分段 `.25–.31 / .38–.44 / .5–.56 / .62–.68 / .74–.86`，沿轴向 `scale: var(--p)`（实测 `"1 0.4268"`）；五张任务卡分段 `.30–.39 / .42–.51 / .54–.63 / .66–.75 / .84–.93`，`opacity: calc(var(--p) * 3)`、`translate: 0 calc((1 − var(--p)) * −70px)`、`rotate: calc((1 − var(--p)) * 7deg)`（实测 `p=0` → `0 / −70px / 7deg`，`p=.989` → `−0.77px / 0.077deg`）；每元素 `p = 1 − (1 − t)³`（easeOutCubic）；`scroll`/`resize` → rAF 节流（passive）。证据：**实测**。
- **接力装配（≤1080px）**：逐元素 `p = clamp((0.74 × innerHeight − top) / (link ? 46 : 70))`；面板 `opacity: calc(.22 + var(--p) * .78)`（实测 `p=.5772` → `0.670216`）、任务卡 `opacity: calc(.25 + var(--p) * .75)`、连接线 `scale: 1 var(--p)`；无粘性。证据：**实测**（390×844）。
- **手机墙横向滚动（≤1000px）**：`overflow-x: auto` + `scroll-snap-type: x proximity` + 右侧 64px 渐隐 `mask-image`；`figure` 宽 `min(66vw, 290px)`、`scroll-snap-align: start`。证据：**实测**。

**持续与签名动效**：

- **可拖拽物理图标块（签名）**：页面 `load` + 字体就绪 + Hero 动画结束后启动；六枚图标块克隆进 `body > .logo-layer`（`z-index 45`，容器 `pointer-events: none`、子元素 `auto`，`cursor: grab` / `:active` `grabbing`），原节点 `visibility: hidden`；`pointerdown`（左键）→ `setPointerCapture` → 弹簧约束（`stiffness .12`、`damping .08`）→ `pointermove` 更新锚点 → `lostpointercapture` 释放。**释放后**：顶部（`scrollY < 24`）弹簧归位（实测 `0.25s` 回到 `(823,50)`、`0.75s` 收敛到 home）；滚动后（`scrollY ≥ 24`）重力下落 + 碰撞 + 翻滚（实测 `scrollY=1400` 时六块全部下落并旋转，`rotate` 达 `3.557rad`）。**物理参数**：`gravity y 2.1`、`restitution .3`、`friction .6`、`frictionStatic .8`、`frictionAir .01`、`density .0022`、`positionIterations 8`、固定子步 `1000/120 ms`。**碰撞集合**：视口左右墙、地面（Hero 底部 / BYO 标题底部）、`h1` 与 BYO `h2` 的逐字形矩形、Hero 按钮 / 奖项 / 段落、设备模型与 BYO 图标块（带倒角静态体）。**被撞摆动**：设备与图标块获得角速度后按 `角加速度 = −130×lean − 15×speed` 阻尼摆动，限幅 设备 `1.2°` / 图标 `3°`，超限 `speed ×= −0.2`，绕顶边支点（**源码**，本次未实测）。**回到顶部**：六块全部归位（实测）。**循环与休眠**：rAF + 120Hz 子步；无拖拽且无摆动 `500ms`、或 `7s` 无位移后休眠，`scroll` / `resize` / `ResizeObserver(150ms)` 唤醒；顶部静置 3s 位置不变（实测）。
- 经勘察确认：**无跑马灯、无 canvas / WebGL 粒子、无无限循环 CSS 动画、无全局动画库**。

**过渡默认**：

- 标准：`color .18s ease`、`background .16s / .18s`、`border-color .16s / .3s`、`transform .18s`

**关键帧动画**：

```css
@keyframes rise {
  0%   { opacity: 0; transform: translateY(16px); }
  100% { opacity: 1; transform: none; }
}
@keyframes mark-in {
  0% { opacity: 0; transform: translateY(28px) rotate(20deg) scale(.6); }
}
@keyframes fade-in {
  0%   { opacity: 0; transform: translateY(8px); }
  100% { opacity: 1; transform: translateY(0); }
}
[data-rise] {
  animation: .7s cubic-bezier(.2, .7, .2, 1) both rise;
  animation-delay: var(--d, 0s);
}
@media (prefers-reduced-motion: no-preference) {
  .hero-float-card { animation: .9s cubic-bezier(.2, .7, .2, 1) both mark-in; }
}
```

**降级**：`prefers-reduced-motion: reduce` 下（实测）——`[data-rise]` 与 `mark-in` 的 `animation-name` 为 `none`；物理不启动（无 `.logo-layer`）；Relay 无粘性轨道（`.stage` 为 `static`、`--p` 为空）；引用行内图标直接可见（`opacity 1`、`translate none`）；导航与语言菜单逻辑不受影响。

---

## 响应式策略

**断点哲学**：桌面端是"缩放舞台 + 精确构图"，窄屏先缩放（`--u` / `--v` / `cqw`），再改结构（绝对定位 → 流式、网格 → 单列、粘性图 → 堆叠面板）。

- **Hero**：≥901px 绝对定位舞台（`--u` 缩放）；561–900px 改流式并用 `--v: 100vw / 670` 缩放（标题 `61 × --v`）；≤560px 标题 `clamp(38px, 11.6vw, 92px)`，图标块改 `container-type: inline-size` + `cqw` 尺寸（实测 `109 / 88 / 46px`），舞台高 `128vw`。
- **奖项区**：≤1240px 月桂 `112 → 78px`、标题 `38 → 23px`、引言 `22 → 18px`；901–1240px 隐藏引言。
- **按钮组**：561–1080px 两列（主按钮与源码按钮跨列）、高 `44px`、`14px`；≤480px 两列网格、主按钮与源码按钮跨满整行。
- **BYO**：≤900px 标题 `18.4vw`、第二行错位 `.62em`、六枚图标块改三列网格（`gap 20px 12px`）；≤560px 尺寸再缩（`100 / 78 / 70 / 86 / 74 / 94px`）。
- **Relay**：≤1080px 隐藏泳道与连线，改为堆叠面板 + 2px 连接线 + 逐元素进度；≤560px 标题 `8.6vw`、第二行不再错位。
- **手机墙**：≤1000px 横向 snap 滚动 + 右侧渐隐；≤1080px 引言列改纵向堆叠并保留左右错位。
- **引用**：≤1080px 顶部间距 `190 → 120px`、署名 `margin-top 40 → 28px`。
- **Wall**：≤1080px 两列（偶数列 `margin-top 64px`）；≤560px 单列、奇偶列左右内边距错位、每列第 3 条起隐藏。
- **Fork**：≤900px 改 `column-reverse` 纵向（`gap 64px`），大引言 `31 → 22px`。
- **CTA**：≤1080px `margin-top 80px`、`padding-bottom 280px`；≤560px 图标堆 `scale .68` 居中、`padding-bottom 210px`。
- **导航 / 页脚**：≤820px 内边距 `20px`、页脚改纵向、链接三列；≤600px 隐藏星标徽章；≤420px 导航内边距 `12px`、链接 `12px`；≤360px 隐藏品牌名。

**关键适配**：

- 标题尺寸：一律 `clamp()` + 视口单位，不做断点跳变。
- 间距：gutter `max(32px, (100vw − 1240px)/2)` → `20px`；区块纵向间距在 ≤1080px 统一收紧。
- 装饰元素：≤1080px 隐藏泳道标签与连线；≤1240px 隐藏 Hero 引言；≤600px 隐藏星标徽章。

---

## 可访问性与最佳实践

**色彩对比**：`#f5f5f5` on `#000` ≈ 19.4:1；`#a3a3a3` on `#000` ≈ 8.3:1；`#737373` on `#000` ≈ 4.0:1（仅用于页脚品牌行与 eyebrow 等 11–13px 小字，若需严格 WCAG AA 请改用 `--fg-muted`）；状态色 `#4ade80` on `#111` ≈ 9.6:1。

**聚焦状态**：全局 `:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; border-radius: 4px }`；`.phones-row:focus-visible { outline-offset: −2px }`（可聚焦横向滚动容器）。

**触控目标**：按钮高 `48px`（≤1080px 为 `44px`）；导航项在 ≤820px 用 `line-height: 34px`；图标块最小 62px。

**运动**：`prefers-reduced-motion: reduce` 下停用全部入场、物理与滚动驱动，内容保持可读（实测）。

**语义与键盘**：`<nav> / <main> / <section> / <footer>`；页面顶部提供跳过导航链接（`.skip`，聚焦时可见）；语言菜单用 `<details>/<summary>`，支持 `Escape` 关闭并归还焦点、点击外部与 `focusout` 关闭；手机墙容器 `tabindex="0"` 支持键盘滚动；图标与装饰图 `aria-hidden="true"`。

---

## 实现说明

- **组件结构**：单文件 HTML，内联 CSS + JS，零构建依赖；语义化区块 + BEM 风格类名。
- **CSS 自定义属性**：全部色彩 / 圆角 / 阴影 / 字体 / 动效 Token 落在 `:root`，组件只引用变量；滚动驱动通过 `--p` / `--scrolled` 变量 + `calc()` 表达，JS 只写变量。
- **字体加载**：Google Fonts `Inter` 可变字体（`wght 100..900`，`font-display: swap`）+ 系统回退；等宽使用系统栈，不额外加载。
- **动画库**：不引入第三方库。入场用 CSS `@keyframes`；揭示用 `IntersectionObserver`；物理用原生 `requestAnimationFrame` + 固定子步（120Hz）+ 指针事件（`setPointerCapture`）。
- **图片资源**：零位图。设备模型、任务列表、Prompt 卡、通知卡、图标与头像全部用 DOM / SVG / CSS 构建，既避免占位图，也避免任何品牌素材进入模板。
- **文案与合规**：全部文案为测试数据（`Demo` 前缀名称、`Demo User` 署名）；页脚资质行统一写 `测试备案号 00000000000000`；不得出现源站品牌名、标语、真实产品 / 模型名或第三方商标。
