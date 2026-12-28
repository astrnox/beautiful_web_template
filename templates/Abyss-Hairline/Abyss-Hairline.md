# Abyss-Hairline

> 来源：某开发者工具（Agent IDE）产品落地页首页，2026-12 抓取，深色模式。示例文案与名称均为测试数据。

## 基本信息

| 属性 | 值 |
|------|-----|
| 风格ID | `abyss-hairline` |
| 显示名称 | Abyss Hairline（深渊发丝） |
| 模式 | 深色（Dark，源站仅深色） |
| 字体类型 | 无衬线为主（Inter）+ 等宽点缀（JetBrains Mono） |
| 描述 | 近黑底色上的发丝描边开发者工具风格：1px 白/7% 边框承担全部分层，72px 负字距标题只用到 500 字重，反色主按钮与终端窗口展台构成唯一"重量"，全站零彩色装饰 |

## 布局创意 (Layout Ideas)

### Header

固定顶栏，高 64px，`z-50`，自身完全透明；内部叠一层**常驻**的毛玻璃背景层（`bg-background/80` + `backdrop-filter: blur(24px)` + 底部 1px 白/6% 描边，实测滚动前后 `opacity` 恒为 1，仅声明了 `opacity 300ms ease-out` 过渡）。三栏布局：左侧 logo（图形 + 文字，gap 10px），中部导航（4 条 13.5px/500 链接，`h-8` + `px-2.5`，白/65 → 纯白悬停），右侧动作组（社交图标 → 数据药丸 → 次级按钮 → 反色主按钮）。

### Hero

居中单列：13px 背书小字 → 72px 单行大标题（`text-balance`，桌面端 `whitespace-nowrap`）→ 最大 864px 的导语（`clamp(16px,1.78vw,20px)`）→ 两枚并排按钮（主 44px 高反色、次 44px 高描边）→ 平台小字。整块内容距顶 128px。标题与按钮之间不插任何装饰图形，重量全部留给下方窗口。

### Tab Bar + App Window Stage

分段控制器（6 枚 tab，容器 `rounded-12px`、白/2.5% 底、1px 白/7% 描边、顶部 inset 高光）悬在应用窗口正上方，指示器以 `transform 300ms cubic-bezier(0,0,.2,1)` 平移；tab 组**自动轮播**（实测约 17s 切换一次，采样粒度 1s）。窗口本体 `rounded-16px`、1px 白/11% 描边、内衬 6px、巨型负扩散阴影，窗口内是完整的三栏产品界面（侧栏 / 会话流 / 详情栏），顶部带 12px 红绿灯。窗口背后垫一块 `blur(64px)` 的白/4.5% 圆角光晕。

### Logo Marquee

单行 logo 跑马灯，3 份轨道副本、`gap: 88px`、`70s linear infinite`（实测 ≈23.5px/s），logo 以 `opacity .75 + scale(.85)` 呈现，进入视口后升到 `opacity 1 + scale(1)`；容器 hover 时 `animation-play-state: paused`。

### 交替图文区（左文右图 / 左图右文）

每屏一事：文案列最大 538px，含 48px 标题、16px 正文与"加粗前缀 + 灰字补充"的要点列表；媒体列是嵌在 `surface` 卡片里的产品界面片段（会话气泡、指标三联卡、列表项）。两列之间 32px 间距，垂直居中。

### 集成清单区

标题下接三组"左标题右图标网格"的横条，每条以 1px 白/6% 分隔线收尾；右侧是 2–4 行图标 + 13.5px 文字的松散网格（gap 16px/32px），全灰度单色处理。

### 手机卡片区

整块 `surface` 大圆角卡片内左文右机：左侧 48px 标题 + 导语 + 三条带 ✓ 的要点 + 两枚描边按钮；右侧是设备外框（1px 白/10% 描边 + 药丸刘海）内的移动端界面。

### Feature Tour Grid（签名区）

三列卡片网格（1152px 容器 / 3×373px / gap 16px）。每张卡：上半部是产品界面截图舞台，下半部是 15px/500 标题 + 14px/1.55 灰字描述，标题行右侧带"Click to inspect"提示。卡片 `rounded-16px`、1px 白/7% 描边、`surface` 底、无阴影。

### Compare Table

整块 `rounded-16px` 描边卡片内的对比表：首列能力名，其后若干产品列，命中列以近白文字 + 状态点标记，未命中列降到白/42%。行间 1px 白/6% 分隔线。

### FAQ

居中单列：768px 宽的居中 48px 标题 + 同宽手风琴列表（每项 66px 高、16px/500 触发器、右侧 16px 箭头），项间 1px 白/7% 分隔线，展开使用高度关键帧动画。页面另一处问答区采用"左标题 + 右列表"的两列变体（左列标题不换行、右列 768px）。

### Final CTA

居中收尾：`py-44`（176px）巨量留白 + 72px 标题 + 两行导语 + 两枚按钮 + 平台小字，上方 1px 白/6% 分隔线。无背景装饰。

### Footer

480px 高、1px 白/6% 顶边：左侧品牌块（logo + 两行 13.5px 灰字说明），右侧三列链接（13px/500 列标题 + 13.5px 灰链接，行距 36px），底部一行版权与背书小字。背景左右两侧是点阵"海草"插画（canvas 绘制，深青绿点阵，opacity .7，静态）。

---

## 完整提示词 (Full Prompt)

# 设计风格：Abyss-Hairline

## 设计哲学

### 核心原则

**用"线"而不是"面"来分区。** 整个页面只有两个明度层级（近黑背景与略亮一档的 surface），所有卡片、面板、表格都靠 1px 白/6–8% 的发丝描边划分边界，阴影只留给一个地方——Hero 的产品窗口。信息层级靠"白度分级"（100 / 90 / 85 / 65 / 60 / 42 / 40）而不是彩色来表达，全站除产品截图内部外不出现任何彩色装饰。

**把产品界面当展品，把文案当注解。** 页面 60% 以上的视觉面积是产品界面截图（窗口、卡片内的会话流、列表），文案只做三件事：一句结论、一段解释、一组要点。标题字重封顶 500，靠负字距与超大字号建立权威感。

**终端原生（terminal-native）。** 圆角克制（按钮 8px、卡片 16px），控件高度精确到 32px / 44px 两档，状态反馈全部是终端语汇：旋转的环形 spinner、错相闪烁的思考点、逐字出现的会话流、红绿灯窗口控件。

### 视觉气质

**情感关键词**：

- *深渊静默* — `#08090A` 不是纯黑而是带一点冷青的近黑，像深海或夜航舱室，长时间注视不刺眼
- *发丝精密* — 1px 描边 + 顶部 inset 高光，像精密仪器的分缝线，暗示"工程级"的可靠
- *无色克制* — 彩色只作为产品截图里的状态信号（琥珀=进行中、蓝=信息、绿=通过）出现，页面自身不参与竞争
- *展台感* — 唯一的大阴影把产品窗口"托"离背景，其余元素全部贴地，视觉重心极其明确

**此设计不是什么**：

- 不是霓虹赛博/暗黑极客风：没有发光描边、没有故障效果、没有等宽大字报
- 不是玻璃拟态彩色风：毛玻璃只出现在顶栏背景层，且底色是近黑而非彩色渐变
- 不是 SaaS 蓝紫渐变风：全站零渐变（唯一"渐变"是 `blur(64px)` 的白色光晕）
- 不是暖色人文风：没有纸张色、没有衬线体、没有插画叙事（页脚点阵插画是唯一的图形，且压到极低明度）

### 此风格的 DNA

#### 1. 近黑三层底色 + 全站发丝描边

`#08090A`（页面）→ `#0E0F11`（surface，卡片/表格/面板）→ `#141517`（surface-2，浮层）。三者明度差极小，靠 1px `rgba(255,255,255,.06–.14)` 描边完成分区；卡片本身不带阴影。

#### 2. 白度分级文字系统

标题纯白 `#FFFFFF`、正文近白 `#F7F8F8`、次级白/85、导航与导语白/65、禁用与未命中白/42、辅助灰 `#8A8F98`。整套层级没有色相变化，只有 alpha 变化，因此任何位置换算成灰度都成立。

#### 3. 负字距大标题 + 字重封顶 500

Hero 72px / 500 / `-0.03em`、区块 48px / 500 / `-0.025em`、小节 28px / 500 / `-0.02em`，行高一律等于字号（1.0）。全站不出现 700/800 粗体，重量感来自尺寸与字距而非笔画。

#### 4. 终端窗口展台

Hero 的产品窗口：16px 圆角、1px 白/11% 描边、6px 内衬、`0 56px 160px -28px rgba(0,0,0,.92)` 巨型负扩散阴影 + `0 0 0 1px rgba(255,255,255,.07)` 外环 + `inset 0 1px 0 rgba(255,255,255,.08)` 顶部高光，窗口内是完整三栏界面与 12px 红绿灯（`#FF5F57` / `#FFBD2E` / `#28C840`）。

#### 5. 反色主按钮

唯一的高对比元素：`#F7F8F8` 底 + `#08090A` 字、8px 圆角、44px 高（Hero）/32px 高（顶栏），悬停降到 `rgba(255,255,255,.9)`。次按钮一律是 1px 描边 + 透明底。

#### 6. 分段控制器指示器

tab 容器 `rounded-12px` + 白/2.5% 底 + 1px 白/7% 描边 + `inset 0 1px 0 rgba(255,255,255,.08)`；指示器是绝对定位的圆角块，切换时 `transform 300ms cubic-bezier(0,0,.2,1)` 平移，面板内容 `opacity 200ms` 交叉淡入。

#### 7. 慢速 logo 跑马灯

`70s linear infinite`、`gap: 88px`、3 份副本（实测 ≈23.5px/s），logo 以 `opacity .75 + scale(.85)` 起步，进入视口后升到 `opacity 1 + scale(1)`；容器 hover 暂停。

#### 8. 页脚点阵插画

canvas 绘制的深青绿点阵"海草"（`#0C332B` → `#1C6B5A`，点缀 `#7EE2F1`），铺在页脚左右两侧，`opacity .7`，静态不动画——是全站唯一的装饰图形。

---

## 设计 Token 系统（DNA）

### 色彩策略

**色彩聚焦**：近黑底 + 近白字的单色体系承担 100% 的页面自身配色；彩色（琥珀/蓝/绿/红黄绿三色）只允许出现在"产品界面截图"内部，作为状态信号；页脚插画使用与背景同族的深青绿。

| Token | 值 | 用法与上下文 |
|:------|:------|:----------------|
| `--background` | `#08090A` | 页面主背景、页脚底色、顶栏毛玻璃层底色（80% alpha） |
| `--surface` | `#0E0F11` | 卡片、对比表、手机卡片、FAQ 面板底 |
| `--surface-2` | `#141517` | 浮层、次级面板、输入框悬停面 |
| `--foreground` | `#F7F8F8` | 正文与标题基色（近白，非纯白） |
| `--primary` | `#F7F8F8` | 主按钮底色 |
| `--primary-foreground` | `#08090A` | 主按钮文字 |
| `--secondary` / `--muted` / `--accent` | `#1A1B1E` | 次级面、禁用面、悬停面 |
| `--muted-foreground` | `#8A8F98` | 卡片描述、页脚链接、要点补充文字 |
| `--border` | `#FFFFFF14`（8%） | 发丝描边基线（实测区间 6%–14%） |
| `--input` | `#FFFFFF1A`（10%） | 输入框描边 |
| `--ring` | `#FFFFFF59`（35%） | 聚焦环 |
| `--radius` | `12px` | 基础圆角（tab 条、FAQ 触发器） |
| 文字白度阶梯 | `rgba(255,255,255,1 / .9 / .85 / .65 / .6 / .42 / .4)` | 标题 → 次级 → 导航 → 未命中/禁用 |
| 描边阶梯 | `rgba(255,255,255,.05 / .06 / .07 / .08 / .1 / .11 / .12 / .14)` | 悬停面 → 分隔线 → 卡片 → 窗口 → 强调 |
| 窗口三色 | `#FF5F57` / `#FFBD2E` / `#28C840` | 窗口控件圆点（12px） |
| 状态信号色 | 琥珀 `#F0B100`（`#EAB308`）、蓝 `#50A2FF`、绿 `#3DDC84` | 仅产品截图内：进行中 / 信息 / 通过 |
| 插画青绿 | `#0C332B` `#104037` `#14523F` `#1C6B5A` + `#7EE2F1`(α .35) | 页脚点阵插画 |

**签名渐变**：无彩色渐变。唯一的"光"是 Hero 窗口背后的柔光块：

```css
.hero-glow{
  position:absolute; inset:-32px 6% 16px;
  border-radius:32px;
  background:rgba(255,255,255,.045);
  filter:blur(64px);
  pointer-events:none;
}
```

### 字体系统

**字体配对**：

- **展示/UI 字体**：`Inter`（可变字重 100–900）— 负字距大标题与全部界面文字，冷静中性
- **等宽字体**：`JetBrains Mono`（可变字重 100–800）— 产品截图内的命令、路径、时间戳、代码片段
- **产品截图内字体**：系统 UI 栈 `-apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif` — 与页面字体刻意区分，让截图"看起来像另一个软件"

**字号阶梯与用法**：

| 元素 | 尺寸 | 字体 | 字重 | 字距 | 备注 |
|:--------|:-----|:-----|:-------|:---------|:------|
| Hero 标题 / 终 CTA 标题 | 72px | Inter | 500 | -2.16px（-0.03em） | 行高 = 字号（72px），`text-balance` |
| 区块标题 | 48px | Inter | 500 | -1.2px（-0.025em） | 行高 48px，可两行（96px） |
| 小节标题 | 28px | Inter | 500 | -0.56px（-0.02em） | 行高 32.2px（1.15） |
| 卡片标题 | 15px | Inter | 500 | normal | 行高 22.5px，右侧带"inspect"提示 |
| 导语 | `clamp(16px,1.78vw,20px)` | Inter | 400 | -0.01em | 行高 1.45，最大宽 864px |
| 正文 | 16px | Inter | 400 | normal | 行高 24px |
| 卡片描述 | 14px | Inter | 400 | normal | 行高 21.7px（1.55），`#8A8F98` |
| 导航链接 | 13.5px | Inter | 500 | -0.0675px（-0.005em） | 行高 20.25px，白/65 |
| 按钮（大） | 14.5px | Inter | 500 | -0.0725px | 高 44px，`padding: 0 20px` |
| 按钮（小） | 13.5px | Inter | 500 | -0.0675px | 高 32px，`padding: 0 12px` |
| Tab | 13px | Inter | 500 | -0.13px（-0.01em） | 高 32px，`padding: 0 14px` |
| 背书/平台小字 | 13px | Inter | 400 | normal | 白/60–70 |
| 页脚列标题 | 13px | Inter | 500 | normal | 纯白 |
| 页脚链接 | 13.5px | Inter | 400 | normal | `#8A8F98`，行距 36px |
| FAQ 触发器 | 16px | Inter | 500 | -0.16px | 项高 66px，`padding: 20px 0` |
| 等宽文本 | 12–13px | JetBrains Mono | 400 | 0.1–0.16px | 截图内命令与时间戳 |

**字重策略**：只用 400 / 500（600 仅出现在产品截图内部）。标题不靠加粗，靠字号 + 负字距 + 纯白。

### 间距与布局

- **容器宽度**：`max-width: 1200px`，左右 `padding: 0 24px`（`site-container`）
- **Header**：64px 高，`position: fixed`，`z-index: 50`
- **区块间距**：常规区块 `padding: 80px 24px`；大区块 `112px 24px`；终 CTA `176px 24px`；Hero 顶部 `128px`
- **网格间隙**：卡片三列 `16px`；图文两列 `32px`；图标网格 `16px / 32px`；要点列表 `10–14px`
- **FAQ 宽度**：768px 居中单列（标题与手风琴同宽）；两列变体为左标题列 + 右 768px 列表
- **卡片内部**：标题区 `padding: 20px 16px`；媒体区贴边（`overflow: hidden` + 16px 圆角裁切）
- **间距阶梯**：`2 / 4 / 6 / 8 / 10 / 12 / 14 / 16 / 20 / 24 / 32 / 44 / 64 / 80 / 112 / 128 / 176`

```css
.site-container{max-width:1200px;margin:0 auto;padding-inline:24px}
.section{padding-block:80px;border-top:1px solid rgba(255,255,255,.06)}
.section-lg{padding-block:112px}
.section-cta{padding-block:176px;text-align:center}
.grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
```

### 边框、表面与阴影

**圆角策略**：控件 8px（按钮、输入、tab、药丸按钮）、容器 12px（tab 条、FAQ 触发器）、卡片 16px（卡片、对比表、窗口）、光晕 32px、徽章 6px、状态点 999px。圆角只用于"可点击/可容纳"的对象，文本块不设圆角。

**边框**：全站只有一种边框——`1px solid rgba(255,255,255,.06–.14)`。分隔线用 6%、卡片用 7%、窗口用 11%、强调描边用 12–14%。禁止 2px 及以上描边。

**阴影系统**：

| Token | 值 | 用法 |
|:------|:------|:------|
| `shadow-window` | `0 56px 160px -28px rgba(0,0,0,.92), 0 0 0 1px rgba(255,255,255,.07), inset 0 1px 0 rgba(255,255,255,.08)` | Hero 应用窗口展台（全站唯一大阴影） |
| `shadow-inset-hairline` | `inset 0 1px 0 rgba(255,255,255,.08)` | tab 条、分段控件、卡片顶部高光 |
| `shadow-pill` | `0 10px 24px rgba(0,0,0,.3)` | 悬浮提示条、截图内浮层 |
| `shadow-sm` | `0 1px 2px rgba(0,0,0,.28)` | 截图内小控件 |
| `glow-hero` | 无阴影，`blur(64px)` + `rgba(255,255,255,.045)` | Hero 窗口背后柔光 |

**纹理与图案**：无噪点、无网格底纹。唯一图形是页脚 canvas 点阵插画（深青绿点阵，`opacity .7`，静态）。

---

## 组件样式与交互

### 按钮

**主按钮（反色）**：

- 背景 `#F7F8F8`，文字 `#08090A`，圆角 8px，字号 14.5px/500（Hero）或 13.5px/500（顶栏）
- 尺寸：高 44px + `padding: 0 20px`（Hero）；高 32px + `padding: 0 12px`（顶栏）；图标与文字 `gap: 8px`
- 悬停：背景降到 `rgba(255,255,255,.9)`（150ms）
- 激活：与悬停同态（无额外下压）
- 聚焦：`outline: 1px auto`（浏览器默认环）或 `ring 2px rgba(255,255,255,.5)`

**次按钮（描边）**：

- 透明底 + `1px solid rgba(255,255,255,.12)`，文字纯白，圆角 8px，高 44px
- 悬停：描边升到 `rgba(255,255,255,.25)`
- 顶栏次按钮用"面"而非"线"：`background: rgba(255,255,255,.04)`，悬停升到 `.07`

**幽灵/文字链**：`13px`、白/70 → 纯白，无背景无描边，用于平台说明与"查看更多"。

**禁用**：`opacity: .4` + `pointer-events: none`，背景保持 `#1A1B1E`。

```css
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;border-radius:8px;
  font-weight:500;letter-spacing:-.005em;text-decoration:none;white-space:nowrap;
  transition:color .15s cubic-bezier(.4,0,.2,1),background-color .15s cubic-bezier(.4,0,.2,1),
             border-color .15s cubic-bezier(.4,0,.2,1),box-shadow .15s cubic-bezier(.4,0,.2,1)}
.btn-lg{height:44px;padding:0 20px;font-size:14.5px}
.btn-sm{height:32px;padding:0 12px;font-size:13.5px}
.btn-primary{background:#f7f8f8;color:#08090a}
.btn-primary:hover{background:rgba(255,255,255,.9)}
.btn-outline{background:transparent;color:#fff;border:1px solid rgba(255,255,255,.12)}
.btn-outline:hover{border-color:rgba(255,255,255,.25)}
.btn-ghost{background:rgba(255,255,255,.04);color:rgba(255,255,255,.85)}
.btn-ghost:hover{background:rgba(255,255,255,.07);color:#fff}
.btn[disabled]{opacity:.4;pointer-events:none}
```

### 分段控制器（Tab 条）

- 容器：`display:inline-flex; gap:2px; padding:4px; border-radius:12px; border:1px solid rgba(255,255,255,.07); background:rgba(255,255,255,.025); box-shadow:inset 0 1px 0 rgba(255,255,255,.08)`
- Tab：`height:32px; padding:0 14px; border-radius:8px; font-size:13px/500`，未选中文字白/42，选中白/88
- 指示器：绝对定位圆角块，切换时 `transform 300ms cubic-bezier(0,0,.2,1)` 平移
- 自动轮播：约 17s 切换一次（实测），点击可立即切换；轮播进度由 `scaleX` 进度条提示
- 面板：内容 `opacity 200ms` 交叉淡入；窗口外层 `opacity 500ms cubic-bezier(0,0,.2,1)`
- 移动端：容器横向滚动（`overflow-x:auto` + 隐藏滚动条）

### 卡片

- 结构：上半部媒体舞台（贴边、`overflow:hidden`）+ 下半部文字区（`padding:20px 16px`）
- 背景 `#0E0F11`、圆角 16px、`1px solid rgba(255,255,255,.07)`、无阴影
- 标题 15px/500 纯白（右侧可带 12px 白/40 的"inspect"提示），描述 14px/1.55 `#8A8F98`
- 悬停：描边升到 `rgba(255,255,255,.16)`（实测）
- 聚焦：描边升到 `rgba(255,255,255,.3)`（实测）

### 输入框

- 背景 `rgba(255,255,255,.025)`、描边 `1px solid rgba(255,255,255,.1)`、圆角 8px、高 40px、`padding: 0 12px`
- 占位符 `#8A8F98`，文字 `#F7F8F8`，等宽字体用于命令/路径输入
- 聚焦：描边 `rgba(255,255,255,.35)` + `box-shadow: 0 0 0 3px rgba(255,255,255,.175)`

### 导航

- 顶栏 64px 固定；logo 为"图形 + 文字"组合，`gap:10px`，悬停 `opacity .8`（150ms）
- 链接 `h-8` + `px-2.5`、13.5px/500、白/65 → 纯白（150ms）
- 数据药丸（星标数）：`h-8`、`px-2`、圆角 8px、白/90，悬停背景 `rgba(255,255,255,.05)`
- 移动端：链接在 `lg` 以下隐藏，保留 logo + 主按钮

### 徽章 / 标签

- 背书徽章：13px、白/60、`gap:8px`（文字 + 小图标），无背景
- 状态标签（截图内）：`padding:1px 7px`、圆角 6px、11–12px、背景为对应状态色 16% alpha
- 计数药丸：`h-5`、`padding:0 6px`、圆角 999px、白/10% 底、白/65 文字

### FAQ 手风琴

- 触发器：`padding:20px 0`、16px/500、`letter-spacing:-.16px`、圆角 12px、透明描边
- 项间 `1px solid rgba(255,255,255,.07)` 分隔线（末项无）
- 箭头：16px SVG，`transition: all`（展开时旋转 180°）
- 展开：`accordion-down` 高度关键帧（`0 → var(--accordion-panel-height)`），实测 **200ms**
- 聚焦：描边 `rgba(255,255,255,.35)` + `ring 3px rgba(255,255,255,.175)`；悬停无变化

### 页脚

- 480px 高、`border-top: 1px solid rgba(255,255,255,.06)`、背景 `#08090A`
- 左：logo + 两行 13.5px `#8A8F98` 说明（最大宽 240px）
- 右：三列，列标题 13px/500 纯白，链接 13.5px `#8A8F98` → 纯白，行距 36px
- 底栏：左右两段 13px 白/60 小字（版权 / 背书），上缘 1px 白/6% 分隔线
- 背景：左右两侧 canvas 点阵插画（深青绿，`opacity .7`）

---

## "大胆要素"（签名元素）

1. **发丝描边取代阴影分层**：全站 99% 的边界是 1px 白/6–8% 描边，阴影只留给 Hero 窗口一个对象，视觉重心因此极其明确。
2. **白度分级文字系统**：文字层级完全用 `rgba(255,255,255,α)` 表达（1 / .9 / .85 / .65 / .6 / .42 / .4），无色相变化，任何配色替换都不破坏层级。
3. **负字距 72px 标题 + 字重封顶 500**：`-0.03em` 字距与 1.0 行高让大标题像被"压紧"的工程标注，全站不出现粗体。
4. **终端窗口展台**：`0 56px 160px -28px rgba(0,0,0,.92)` 负扩散巨型阴影 + 内外双描边 + 12px 红绿灯，把产品界面托成唯一主角。
5. **反色主按钮**：近白底近黑字是页面里唯一的高对比块，8px 圆角、44px 高，悬停只降到 90% 白。
6. **分段控制器指示器平移**：tab 指示器以 `transform 300ms cubic-bezier(0,0,.2,1)` 滑动，配合面板 200ms 交叉淡入，是全站最"贵"的交互。
7. **70s 慢速 logo 跑马灯**：≈23.5px/s 的极慢速横向滚动，`gap: 88px`，logo 从 `scale(.85)/opacity .75` 起步，离屏自动暂停，容器 hover 暂停（声明）。
8. **页脚点阵海草插画**：canvas 绘制的深青绿点阵（`#0C332B`→`#1C6B5A`），`opacity .7`、静态，是全站唯一的装饰图形。

---

## 效果与动画

**运动哲学**：运动只服务于"系统正在运行"这一条叙事——spinner 在转、思考点在闪、会话流在逐条出现、tab 指示器在滑动。没有任何装饰性弹跳、视差轰炸或入场编排；入场动画统一为 16px 上移 + 淡入的克制位移。

**交互状态矩阵**（实测，1440×900，`reduced_motion: no-preference`）：

| 组件 | Hover | Focus | Active | 时长/缓动 |
|:------|:------|:------|:-------|:----------|
| 导航链接 | 文字 白/65 → `#FFFFFF` | 浏览器默认 `1px auto` 环 | 同 hover | 150ms `cubic-bezier(.4,0,.2,1)` |
| 顶栏次按钮 | 背景 白/4% → 白/7%，文字 白/85 → `#FFFFFF` | `ring 2px rgba(255,255,255,.5)` | 同 hover | 150ms `cubic-bezier(.4,0,.2,1)` |
| 顶栏数据药丸 | 背景 透明 → 白/5%，文字 白/90 → `#FFFFFF` | 默认环 | 同 hover | 150ms `cubic-bezier(.4,0,.2,1)` |
| 主按钮 | 背景 `#F7F8F8` → `rgba(255,255,255,.9)` | 默认环 / `ring 2px 白/50` | 同 hover | 150ms `cubic-bezier(.4,0,.2,1)` |
| 描边按钮 | 描边 白/12% → 白/25%，背景 透明 → 白/4% | 默认环 | 同 hover | 150ms `cubic-bezier(.4,0,.2,1)` |
| Tab | 无悬停态（仅选中态变化：白/42 → 白/88） | 默认环 | — | 200ms `cubic-bezier(.4,0,.2,1)` |
| 特性卡片 | 描边 白/7% → 白/16% | 描边 白/7% → 白/30% | 同 hover | 150ms `cubic-bezier(.4,0,.2,1)` |
| FAQ 触发器 | 无悬停态 | 描边 透明 → 白/35% + `ring 3px 白/17.5%` | — | 150ms `cubic-bezier(.4,0,.2,1)` |
| 页脚链接 | 文字 `#8A8F98` → `#FFFFFF` | 默认环 | 同 hover | 150ms `cubic-bezier(.4,0,.2,1)` |

> 注：以上均为实测（1440×900，`reduced_motion: no-preference`，`locator.hover()` + `:focus-visible` 采样）。源站"激活"态与悬停态同值，无额外下压或缩放。

**入场与滚动驱动**：

- **入场动画（实测）**：卡片/面板初始 `opacity: .001` + `translateY(16px)`，进入视口（IntersectionObserver）后约 **450ms** 过渡到 `opacity: 1` + `translateY(0)`，缓动为减速曲线（实测采样：16px → 11.0px → 5.9px → 1.6px → 0，opacity .06 → .31 → .63 → .90 → 1）。由 JS 逐帧驱动（元素上无 CSS transition / WAAPI 动画）。
- **跑马灯 logo 进场（实测）**：logo 项从 `opacity .75 + scale(.85)` 升到 `opacity 1 + scale(1)`（`transition: opacity 150ms`），进入视口时触发一次，非滚动连续映射。
- **截图舞台缩放（实测为静态）**：卡片内的界面舞台（`class*="_stage"`）带固定 `scale`（实测 0.66 / 0.685 / 0.38），在 0–6400px 的 8 个滚动位置采样**数值不变** → 不是滚动驱动效果，而是布局常量。
- **顶栏毛玻璃层（实测常驻）**：`bg-background/80` + `backdrop-filter: blur(24px)` + 底部 1px 白/6%，滚动前后 `opacity` 恒为 1；仅声明了 `opacity 300ms cubic-bezier(0,0,.2,1)` 过渡，未观察到淡入淡出。
- **视差位移（推断）**：单次滚动采样中观察到个别浮层（`pointer-events-none absolute z-30`）出现 `translate(-59px, 8px)`，后续 8 个滚动位置复测未复现，**不作为签名动效**。

**持续与签名动效**：

- **logo 跑马灯（实测）**：`marquee` 关键帧 `translateX(0 → calc(-100% - var(--gap)))`，`70s linear infinite`，`--gap: 88px`，3 份轨道副本；实测位移 46.96px / 2.0s ≈ **23.5px/s**；离屏时 `playState: paused`（实测），容器 hover 暂停为类名声明（`group-hover:[animation-play-state:paused]`，元素持续位移无法稳定悬停，**未实测**）。
- **环形 spinner（实测）**：`bam-spin` / `spin`，`1s linear infinite`（22+ 个实例），用于"任务进行中"状态点。
- **思考点阵（实测）**：`bam-dot`，`1.2s ease-in-out infinite`，`opacity 1 → .3 → 1`，9 个 2px 点以负延迟（`-0.68s` ~ `-1.2s`）错相闪烁。
- **吉祥物眨眼（实测）**：`bots-blink`，`5.2s infinite`，眼睑 `scaleY(0)` → `95.5%` 时 `scaleY(1)` → 回落，两组延迟 `0s` / `2.3s`。
- **tab 自动轮播（实测）**：6 枚 tab 约 **17s** 自动切换一次（1s 粒度采样，切换发生在 16.4s–17.4s 之间）；指示器 `transform 300ms cubic-bezier(0,0,.2,1)` 平移，面板 `opacity 200ms` 交叉淡入，窗口外层 `opacity 500ms cubic-bezier(0,0,.2,1)`。
- **FAQ 手风琴（实测）**：点击后 `aria-expanded` 由 `false` → `true`，面板执行 `accordion-down` 关键帧 **200ms**（高度 0 → 121.5px），箭头 `transition: all`。
- **进度条（实测存在，驱动方式未确证）**：`origin-left` + `will-change: transform` 的 `scaleX` 进度条（`bg-white/65`），实测到 `scaleX` 由 0.055 变化到 0.059；推断为 tab 轮播进度指示。
- **页脚 canvas 插画（实测）**：360×120 画布拉伸至 1440×479，`opacity .7`，间隔 1s 两次采样 `toDataURL` 完全一致 → **静态，不做逐帧动画**。

**过渡默认**：

- 标准：`150ms cubic-bezier(.4,0,.2,1)`（颜色 / 背景 / 描边）
- Tab：`200ms cubic-bezier(.4,0,.2,1)`
- 指示器 / 顶栏层：`300ms cubic-bezier(0,0,.2,1)`
- 窗口淡入：`500ms cubic-bezier(0,0,.2,1)`

**关键帧动画**：

```css
@keyframes marquee{from{transform:translateX(0)}to{transform:translateX(calc(-100% - var(--gap,88px)))}}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes dot-pulse{0%,100%{opacity:1}50%{opacity:.3}}
@keyframes blink{0%,93%,100%{transform:scaleY(0)}95.5%{transform:scaleY(1)}}
@keyframes accordion-down{from{height:0}to{height:var(--accordion-panel-height,auto)}}
@keyframes accordion-up{from{height:var(--accordion-panel-height,auto)}to{height:0}}
```

**降级**：源站在 `prefers-reduced-motion: reduce` 下实测停用跑马灯与 spinner（`playState: paused`，0 个 running），但入场位移仍会执行（卡片滚动到位后仍从 `opacity .001 + translateY(16px)` 变为最终态）。**复刻时建议完全降级**：`@media (prefers-reduced-motion: reduce)` 下停用跑马灯、spinner、眨眼、tab 轮播与入场位移，内容直接以最终态呈现，仅保留 150ms 颜色/描边过渡。

---

## 响应式策略

**断点哲学**：桌面优先，控件尺寸不变（32px / 44px 两档），靠隐藏次要信息与重排网格降级；产品截图始终保持完整比例，靠容器裁切而非缩放。

- **Header**：`lg` 以下隐藏导航链接，`sm` 以下仅保留 logo + 主按钮；顶栏左右内边距降到 16px
- **Hero**：标题 `clamp(40px, 6.4vw, 72px)`，导语在 `md` 以下换成 15px 版本（最大宽 448px），按钮在移动端改为全宽纵向堆叠（最大宽 384px）
- **Tab 条**：`overflow-x: auto` + 隐藏滚动条，保持 32px 高度不变
- **应用窗口**：宽度 100%，内部三栏在 `md` 以下折叠为单栏（侧栏隐藏）
- **图文两列**：`1024px` 以下改为单列，文案在上、媒体在下
- **特性卡片网格**：3 列 → `1024px` 2 列 → `768px` 1 列，间隙保持 16px
- **FAQ**：保持 768px 居中单列，`768px` 以下改为 100% 宽度
- **页脚**：三列链接 → 两列 → 单列；点阵插画在 `768px` 以下隐藏

**关键适配**：

- 标题尺寸用 `clamp()` 连续缩放，不设中间断点跳变
- 区块纵向内边距：`176px → 112px → 80px → 56px`
- 装饰元素（Hero 光晕、页脚插画）在小屏优先隐藏，保留描边与留白

---

## 可访问性与最佳实践

**色彩对比**：正文 `#F7F8F8` on `#08090A` ≈ 19:1；导航白/65 ≈ 11:1；辅助灰 `#8A8F98` ≈ 6.4:1；未命中态白/42 ≈ 5.2:1（仅用于非关键信息）。产品截图内的灰字（`#ACACAC` on `#0A0A0A`）≈ 8:1。

**聚焦状态**：可见聚焦环为 `ring 2px rgba(255,255,255,.5)`（按钮）或 `描边 白/35% + ring 3px 白/17.5%`（FAQ 触发器）；纯链接使用浏览器默认 `1px auto` 环。聚焦环不依赖颜色（白色在近黑底上恒定可见）。

**触控目标**：主按钮 44px 高（达标）；导航与次按钮 32px 高（桌面端可接受，移动端建议提升到 40px）；tab 32px 高 × 最小 114px 宽。

**运动**：`prefers-reduced-motion: reduce` 下停用跑马灯 / spinner / 眨眼 / 入场位移，保留颜色与描边过渡（150ms）。

**语义**：Tab 使用 `role="tablist"` / `role="tab"` + `aria-selected`；手风琴使用 `aria-expanded`；装饰性 canvas 标注 `aria-hidden`；选区样式 `selection:bg-white/20 selection:text-white`。

---

## 实现说明

- **组件结构**：单文件 HTML + 原生 CSS（`:root` Token）+ 少量原生 JS（IntersectionObserver 入场、tab 指示器、rAF 跑马灯/进度条）。零构建依赖。
- **CSS 自定义属性**：全部颜色 / 圆角 / 阴影 / 字号 / 动效时长收敛到 `:root`，组件只引用变量；深色为唯一主题（源站仅深色），如需浅色可整体翻转 `--background` / `--foreground` / `--border` 三组变量。
- **字体加载**：`Inter` 与 `JetBrains Mono` 可变字体（`font-display: swap`），标题与正文共用同一字体文件，仅字重不同。
- **动画库**：不需要。入场用 IntersectionObserver + CSS transition（`450ms cubic-bezier(.16,1,.3,1)`），跑马灯用 CSS `@keyframes`，指示器用 `transform` 过渡。
- **产品截图**：用 HTML/CSS 重建界面骨架（窗口 chrome、侧栏、会话流、列表），避免使用任何位图占位；截图内文字使用系统 UI 字体栈以与页面字体区分。

```css
:root{
  --background:#08090a; --surface:#0e0f11; --surface-2:#141517;
  --foreground:#f7f8f8; --muted:#1a1b1e; --muted-foreground:#8a8f98;
  --primary:#f7f8f8; --primary-foreground:#08090a;
  --border:#ffffff14; --input:#ffffff1a; --ring:#ffffff59; --radius:12px;
  --font-sans:"Inter",system-ui,-apple-system,"Segoe UI",sans-serif;
  --font-mono:"JetBrains Mono",ui-monospace,SFMono-Regular,monospace;
  --ease-standard:cubic-bezier(.4,0,.2,1);
  --ease-decel:cubic-bezier(0,0,.2,1);
  --ease-entrance:cubic-bezier(.16,1,.3,1);
  --shadow-window:0 56px 160px -28px rgba(0,0,0,.92),0 0 0 1px rgba(255,255,255,.07),
                  inset 0 1px 0 rgba(255,255,255,.08);
}
```
