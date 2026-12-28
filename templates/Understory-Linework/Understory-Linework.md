# Understory Linework

> 来源：https://paseo.sh/ （仅作风格来源注记；本文档与配套组件库中的品牌名、logo、专有文案、第三方产品与模型名称均已替换为中性占位，示例文案与名称均为测试数据）

## 基本信息

| 属性 | 值 |
|------|-----|
| 风格ID | `understory-linework` |
| 显示名称 | Understory Linework |
| 模式 | Light（默认）/ Dark（`html[data-theme="dark"]` 翻转） |
| 字体类型 | sans-serif（Geist 正文 + Plus Jakarta Sans 展示 + 系统等宽微标签） |
| 描述 | 锌灰单色画布上的手绘线稿"林下层"植物与等距线稿图解：发丝边、极淡表面态、1px 环 + 柔影的产品窗口，指针可拨动的枝叶与受惊飞离的蝴蝶。 |

## 布局创意 (Layout Ideas)

### Header

三段式网格 `grid-cols-[1fr_auto_1fr]`（≤1023px 退化为 `1fr_auto`）：左为 22px 高的字标 + 14px 线稿图形标，中为 7 条 14px 导航链接（`px-2 py-1.5`、`rounded-md`、间距 4px），右为图标按钮簇（语言、主题、社交、Star 计数），每个 `h-8 rounded-lg`。容器 `max-w-[1160px]`、`px-5 sm:px-8 md:px-14`、`py-4 md:py-5`。header 为 `static`，随文档滚走（不吸顶、无毛玻璃）。

### Hero

左对齐单列：`h1`（36px → md 60px，行高 1.05 → 1.02，字重 600，字距 −0.025em，`text-wrap: balance`，展示字体）→ 副文案（18px/1.625，`max-w-lg`，muted-foreground）→ CTA 行（近黑实心主按钮 + 3 个 1px 描边图标按钮，gap 12px）。背景是三层景深的线稿植物插图（far `blur(3.5px)` / mid `blur(0.35px)` / near `blur(13px)` + opacity .45），四周用 mask 渐隐，标题与产品窗口所在区域被"净空"（插图不进入）。插图之上有 2 只线稿蝴蝶。

### 产品舞台（Tab 胶囊 + 窗口）

Hero 下方先是一行胶囊标签（5 个，`rounded-full`，13px→14px，激活态由 `bg-surface-active` + 内嵌 1px 环的指示器表达），随后是**满出血**（宽 1336px，超出 1160px 容器）的产品窗口：1px 环 + `0 24px 64px -24px` 柔影、约 19px 圆角、内部为三栏应用界面（侧栏列表 / 会话区 / 变更面板）。窗口内容以 1280×734 为设计基准，用 `transform: scale(1.04375)` 顶左对齐铺满。

### Statement

单段 28px 展示字体陈述（`max-w-[46rem]`、`leading-[1.4]`、muted-foreground、`text-balance`），上下留白 80/96/128px。

### Providers

`lg:grid-cols-[minmax(0,392px)_minmax(0,1fr)]`、`gap-x-14 xl:gap-x-20`、`items-center`：左列 `h2`（32px/1.16）+ 17px 说明 + 带箭头链接；右列为 3 列名称网格（`gap-x-6 gap-y-7`），每项为 15px 名称 + 12px 次要说明。

### Sponsors

14px/400 的小标题 + 右侧"成为赞助商"链接；下方 3 列文字卡（`gap-x-10 gap-y-9`，每卡 `max-w-[20rem]`）：15.5px 描述 + 12px 等宽域名。无背景、无边框，仅靠排版分组。

### Phones

居中 `h2`（32px）+ 17px 说明，下方 3 台手机线稿外框（等距/透视轻微倾斜，圆角约 13.5%/6.2%），屏内为应用界面切片（状态栏 18:54、进度条、列表项、聊天气泡、diff 代码）。手机外框为 3px 近黑描边 + 白色屏面。

### Machines（图解舞台）

`rounded-[20px]` 舞台面板（`bg-linear-to-b from-stage-top to-stage-bottom`，即 #f6f6f7 → #eeeef0）+ 等距线稿图解 SVG：笔记本、手机、服务器、迷你主机、塔式主机由 1.15px 线稿连线，6 条连线上有虚线脉冲（`stroke-dasharray: 3 97`，9s 线性循环，错相 1.7s）。图解下方 3 张卡片（`gap-3`，14px 圆角，`bg-card`）：线稿图标 + 17px/500 标题 + 15px 说明 + 箭头链接。

### Plugins

两段式：上半为左文右窗口（392px / 1fr）；下半"社区插件"为左列文字 + 3 条箭头链接，右列 2 列插件卡（`gap-3`，`rounded-[14px] bg-card p-[18px]`，图标 40px + 15px/500 标题 + 13.5px 描述 + 12px 作者与安装量）。

### Automation

`h2` + 17px 说明，下方 3 张卡片（`gap-x-3 gap-y-10`）：卡内分别是聊天气泡（`rounded-[11px] bg-mock-surface2 px-[13px] py-[8px] 13px`）、终端输出（等宽 11.5px/1.75）、代码块（语法着色）；卡下为 18px/500 标题 + 15px 说明 + 箭头链接。

### Triggers

`rounded-[20px] bg-surface-code px-5 py-7 sm:px-10 sm:py-9` 面板，内部 5 列网格 `1fr auto 12rem auto 1fr`：触发源 2×3 胶囊（`rounded-lg bg-mock-surface2`）→ 箭头 → 中心 Hub 卡（`rounded-[14px]`，图标 + 20px 标题 + 13px 说明）→ 箭头 → 机器列表（含状态点与图标）。面板下方为主按钮 + 箭头链接。

### Testimonials

居中 44px `h2`（`max-w-[17ch]`），四周有镜像的静态林下层插图；下方 3 列瀑布流卡片（`rounded-[14px] bg-card p-[22px]`，15.5px 引文 + 13.5px 作者名 + 12px 等宽 handle + 24px 头像）。

### Values

44px `h2` + 17px 说明，下方 6 项 3 列网格（`gap-x-12 gap-y-9 lg:gap-y-11`）：16px/500 标题 + 15px 说明，无卡片背景。

### Support

左列 `h2` + 4 条箭头链接；右列 15px 段落 + 21 列 40px 头像网格（`gap-x-1 gap-y-2.5`，超出以 `+N` 计数圆环收尾）+ 12px 等宽署名。

### FAQ

左列 392px `h2`，右列为原生 `<details>` 手风琴（`py-3`，分隔线 1px hairline）：`summary` 为 15px 问题 + 右侧 `+` 图标（展开时旋转 45°），正文 15px/1.55。

### Final CTA

居中 44px `h2` + 17px 说明 + CTA 行（主按钮 + 3 个描边图标按钮），背景为镜像的静态林下层插图（`understory-still`）。

### Footer

`pt-24 pb-12 md:pt-30 md:pb-14`，5 列链接列表：列头为 11px 等宽大写（`tracking-[0.12em]`、extra-muted-foreground），链接 14px muted-foreground（hover → foreground）。底部一行法律信息（含测试备案号占位）。

---

## 完整提示词 (Full Prompt)

# 设计风格：Understory Linework

## 设计哲学

### 核心原则

1. **让"空白"成为主角**：整页只有锌灰单色 + 一种近黑墨色，所有彩色都被压进产品窗口内部（状态绿、diff 红、语法色）。页面级的视觉重量来自留白、字号与线稿，而不是色块。
2. **线稿承担全部叙事**：植物、蝴蝶、设备、图标全部是 1–1.3px 的单色描边 + 极淡填充（`fill-opacity .07–.85`）。线稿既做装饰（林下层插图）也做说明（等距图解），风格统一。
3. **克制的界面层**：界面元素只用"背景差 + 1px 发丝边 + 1px 环"表达层级，不用阴影堆叠；唯一的柔影留给产品窗口与浮层。
4. **物理感只给自然物**：枝叶会随风摆、会被指针拨动并回弹；界面元素只有 150ms 的状态过渡，不做弹跳、不做位移入场。
5. **动效可被关掉**：所有环境动效在 `prefers-reduced-motion` 下停摆，插图退化为静态线稿，信息完整性不受影响。

### 视觉气质

**情感关键词**：

- *安静* — 大面积 #fff 与 96–168px 的区块间距，标题只有 60px，没有一处高饱和。
- *书卷气* — 手绘感的植物线稿与等距工程线稿并置，像一本自然志的插图页。
- *精密* — 1px 发丝边、11px 等宽大写微标签、12px 状态点、精确到 0.15° 的摆幅。
- *可触* — 枝叶随指针弯曲回弹、蝴蝶受惊飞离，是"可以拨弄的插图"。
- *冷静的产品感* — 近黑实心主按钮、胶囊标签、1px 环 + 柔影的窗口，把视线收束到产品。

**此设计不是什么**：

- 不是"自然/有机"风格的暖色纸张与大地色——这里只有锌灰与近黑。
- 不是玻璃拟态/霓虹/渐变堆叠——没有 backdrop-filter，没有发光，没有彩色渐变。
- 不是动效优先的滚动叙事——没有滚动入场、没有视差、没有吸顶导航。
- 不是插画压倒内容的装饰主义——插图始终避让标题与产品窗口，且透明度极低。

### 此风格的 DNA

#### 1. 三层景深的林下层线稿插图

首屏与结尾 CTA 的植物插图分 far / mid / near 三层：far 用 `#f5f5f6` + `blur(3.5px)`，mid 用 `#dadadd` + `blur(0.35px)`，near 用 `#f1f1f2` + `blur(13px)` + `opacity .45`。三层叠出"景深"，且整体被上下 mask 渐隐（顶部 210px 渐隐、底部 560px 椭圆净空）。标题与产品窗口区域被几何"净空"，插图永不压字。

#### 2. 指针可拨动的枝叶（弹簧物理）

每根枝条（spray）是一个 `transform-origin: 0 0` 的绝对定位容器，CSS 关键帧驱动 ±0.15–0.36° 的呼吸摆动；指针掠过时 JS 用弹簧-阻尼模型给命中半径内的枝条叠加内联 `rotate(θ)`（实测可达 ±2.6°，mid 层夹取 ±2.6°、far 层 ±1.6°），静止后清空内联 transform，把控制权还给 CSS。

#### 3. 会受惊飞离的线稿蝴蝶

2 只蝴蝶停栖在叶片上（`opacity .66`，`data-visible` 控制 0.8s 淡入）。指针靠近到 76px 内即起飞（初速 46px/s + 升力），翅膀逐帧重写路径；光标远离 178px 持续 0.42s 后换枝降落（实测全程约 2.3s，峰值约 300px/s）。停栖时翅膀仍有约 2s 周期的缓慢开合。

#### 4. 等距线稿图解 + 虚线脉冲

设备图解是纯描边 SVG（`stroke-opacity .42 / .2 / .15` 三档线宽层级），连线上叠 6 条 `stroke-dasharray: 3 97` 的短划脉冲，9s 线性循环、每条错相 1.7s，像数据沿线缆流动。

#### 5. 1px 环 + 单一柔影的产品窗口

窗口用 `ring-1`（#18181b1f）+ `shadow-[0_24px_64px_-24px_#18181b24]`、圆角约 19px，内部界面用独立的 `--color-mock-*` 表面阶梯（#fff / #fafafa / #f4f4f5 / #e4e4e7 / #d4d4d8），与页面级 Token 分离——产品可以换肤，页面不会。

#### 6. 胶囊标签 + 共享布局指示器

标签激活态是一枚 `bg-surface-active` + 内嵌 1px 环的绝对定位胶囊；切换时指示器以 340ms `cubic-bezier(0.22, 0.61, 0.36, 1)` 从旧标签的位置与尺寸滑到新标签（translate + scaleX 同时收敛），面板以同一曲线交叉淡变。

#### 7. 11px 等宽大写微标签

页脚列头、图解标签、署名一律 `font-mono 11px uppercase tracking-[0.12em]`、色值 `#6b6b74`——这是全页唯一的"工程感"字体，用来平衡植物线稿的柔软。

---

## 设计 Token 系统（DNA）

### 色彩策略

**色彩聚焦**：页面级只有"近黑墨 + 锌灰阶 + 白"，所有语义色（成功/警告/危险/运行中）都做成低饱和的墨色调（#3e704a / #8f6224 / #9d433b），只在小圆点（#299f51 / #b37824 / #dc2626 / #268ae0）与产品窗口内部出现。深色模式是同一套语义的翻转：背景纯黑 #000，线稿换成 #2c2c2c / #0b0b0b / #111111。

| Token | Light | Dark | 用法与上下文 |
|:------|:------|:-----|:----------------|
| `--color-background` | `#fff` | `#000` | 页面底色 |
| `--color-foreground` | `#18181b` | `#fafafa` | 标题、正文、主按钮底色 |
| `--color-muted` | `#f4f4f5` | `#0a0a0a` | 次级面（面板、列表 hover 前） |
| `--color-muted-foreground` | `#52525b` | `#a1a1aa` | 说明文字、导航默认色 |
| `--color-extra-muted-foreground` | `#6b6b74` | `#71717a` | 11px 微标签、图标默认色 |
| `--color-card` | `#f5f5f6` | `#0e0e0e` | 卡片底色（插件卡、评价卡、机器卡） |
| `--color-popover` | `#fff` | `#0f0f0f` | 浮层底色 |
| `--color-border` | `#e4e4e7` | `#1c1c1c` | 常规 1px 边框 |
| `--color-hairline` | `#18181b17` | `#ffffff14` | 发丝边（分隔线、卡片描边） |
| `--color-hairline-strong` | `#18181b29` | `#ffffff24` | 描边按钮边框、指示器内嵌环 |
| `--color-surface-subtle` | `#18181b06` | `#ffffff05` | 极淡面（代码块头） |
| `--color-surface-hover` | `#18181b0b` | `#ffffff0d` | 悬停面（导航、图标按钮、描边按钮） |
| `--color-surface-active` | `#18181b14` | `#ffffff17` | 激活面（标签指示器、卡片 hover） |
| `--color-surface-code` | `#f7f7f8` | `#0a0a0a` | 代码/图解面板底色 |
| `--color-prose` | `#18181bc7` | `#ffffffa8` | 长文正文（78% 墨色） |
| `--color-prose-strong` | `#18181beb` | `#ffffffd9` | 强调正文（92% 墨色） |
| `--color-primary` | `#3f3f46` | `#d4d4d8` | 主色（次级按钮底） |
| `--color-accent-text` | `#3f3f46` | `#d4d4d8` | 文字强调/聚焦轮廓色 |
| `--color-emphasis` | `#a1a1aa` | `#3a3a3a` | 装饰性弱化文字（勿用于正文） |
| `--color-ring` | `#18181b52` | `#ffffff4d` | 聚焦环（2px） |
| `--color-popover-shadow` | `#18181b1f` | `#00000073` | 浮层阴影色 |
| `--color-mockup-ring` | `#18181b1f` | `#ffffff24` | 产品窗口 1px 环 |
| `--color-mockup-shadow` | `#18181b24` | `#000000a6` | 产品窗口柔影 |
| `--color-stage-top` / `--color-stage-bottom` | `#f6f6f7` / `#eeeef0` | `#161616` / `#0b0b0b` | 图解舞台渐变 |
| `--color-drawing-side` / `--color-drawing-top` | `#f3f3f5` / `#fbfbfc` | `#0d0d0d` / `#131313` | 线稿图解的侧面/顶面填充 |
| `--color-status-success` / `-warning` / `-danger` | `#3e704a` / `#8f6224` / `#9d433b` | `#6cb17b` / `#c09664` / `#d8847b` | 语义文字色（低饱和） |
| `--color-dot-success` / `-warning` / `-danger` / `-running` | `#299f51` / `#b37824` / `#dc2626` / `#268ae0` | `#35c264` / `#db932e` / `#d8847b` / — | 6px 状态点 |
| `--understory-ground` | `#fbfbfb` | `#030303` | 插图地面填充 |
| `--understory-ink` | `#dadadd` | `#2c2c2c` | mid 层线稿色 |
| `--understory-far` | `#f5f5f6` | `#0b0b0b` | far 层线稿色 |
| `--understory-near` | `#f1f1f2` | `#111111` | near 层线稿色（opacity .45 / .5） |
| `--understory-butterfly` | `#5f5f66` | `#8c8c8c` | 蝴蝶线稿色（opacity .66 / .72） |

产品窗口内部（与页面 Token 分离的"mock"表面）：

| Token | Light | Dark | 用法 |
|:------|:------|:-----|:------|
| `--color-mock-surface0..4` | `#fff` / `#fafafa` / `#f4f4f5` / `#e4e4e7` / `#d4d4d8` | `#000` / `#0a0a0a` / `#181818` / `#303030` / `#454545` | 窗口五级表面 |
| `--color-mock-fg` / `-muted` | `#1a1a1e` / `#71717a` | `#fafafa` / `#a1a1aa` | 窗口文字 |
| `--color-mock-border` / `-accent` | `#e4e4e7` / `#dcdce0` | `#161616` / `#252525` | 窗口分隔线 |
| `--color-mock-accent` / `-bright` | `#20744a` / `#1e7e48` | `#20744a` / `#7ccba0` | 窗口内强调绿（链接、通过态） |
| `--color-mock-diff-add` / `-remove` | `#3e704a1a` / `#9d433b17` | `#6cb17b26` / `#d8847b26` | diff 行底色 |
| `--color-mock-diff-add-fg` / `-remove-fg` | `#15803d` / `#b91c1c` | `#7ccba0` / `#d8847b` | diff 行文字 |
| `--color-syn-keyword` / `-string` / `-number` / `-function` / `-tag` / `-comment` | `#cf222e` / `#0a3069` / `#0550ae` / `#8250df` / `#116329` / `#6e7781` | 同左（暗色下换用亮一档） | 代码语法着色 |

**签名渐变**（仅两处）：

```css
/* 图解舞台：自上而下的极淡灰阶 */
.stage-panel {
  background-image: linear-gradient(to bottom in oklab,
    var(--color-stage-top) 0%, var(--color-stage-bottom) 100%);
}

/* 插图顶部渐隐（mask） */
.understory-top-fade {
  background: var(--color-background);
  -webkit-mask-image: linear-gradient(to bottom, #000 0, #000 78px,
    rgb(0 0 0 / .42) 62%, transparent 100%);
          mask-image: linear-gradient(to bottom, #000 0, #000 78px,
    rgb(0 0 0 / .42) 62%, transparent 100%);
}
```

### 字体系统

**字体配对**：

- **展示字体**：`"Plus Jakarta Sans Variable", "Geist Variable", ui-sans-serif, system-ui, sans-serif` — 所有 h1/h2/h3，600 字重 + 负字距，气质现代而克制。
- **UI/正文字体**：`"Geist Variable", ui-sans-serif, system-ui, sans-serif` — 正文、按钮、导航、卡片，400/500。
- **产品窗口字体**：`-apple-system, BlinkMacSystemFont, var(--font-sans)` — 窗口内文字更"原生"，与页面形成微妙区分。
- **等宽字体**：`ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace` — 11px 大写微标签、域名、handle、终端与代码。

**字号阶梯与用法**（桌面 1440px 数值；括号内为移动端）：

| 元素 | 尺寸 | 字体 | 字重 | 行高 | 字距 | 备注 |
|:--------|:-----|:-----|:-------|:---------|:---------|:------|
| Hero 标题 `h1` | 60px（36px） | 展示 | 600 | 1.02（1.05） | −0.025em（−1.5px） | `text-wrap: balance`，两行内 |
| 章节标题 `h2` | 32px（26px） | 展示 | 600 | 1.16（1.18） | −0.022em（−0.704px） | `text-wrap: balance` |
| 宣言式 `h2` | 44px | 展示 | 600 | 1.16 | −0.028em（−1.232px） | 居中，`max-w: 17ch` |
| 陈述段 | 28px（22px） | 展示 | 500 | 1.3（1.4） | −0.014em | `max-w: 46rem`，muted-foreground |
| 子节标题 `h3` | 24px | 展示 | 600 | 1.2 | −0.022em | "社区插件"等 |
| 卡片标题 `h3` | 18px / 17px / 16px | UI | 500 | 1.45 / 1.5 / 1.5 | normal | 三档卡片标题 |
| 卡片小标题 `h4` | 15px | UI | 500 | 1.5 | normal | 插件名 |
| Hero 副文案 | 18px（16px） | UI | 400 | 1.625 | normal | `max-w: 512px`，muted-foreground |
| 章节正文 | 17px | UI | 400 | 1.55 | normal | muted-foreground |
| 正文 | 16px | UI | 400 | 1.5 | normal | 默认 |
| 卡片正文 | 15px / 15.5px | UI | 400 | 1.5 | normal | 评价引文用 15.5px |
| 次要文字 | 13.5px / 13px / 12px | UI | 400 | 1.5 | normal | 插件描述、作者、时间 |
| 微标签 | 11px | 等宽 | 400 | 1.43 | 0.12em（1.32px） | `text-transform: uppercase`，extra-muted |
| 导航链接 | 14px | UI | 400 | 1.43 | normal | `px-2 py-1.5` |
| 胶囊标签 | 14px（13px） | UI | 400 | 1.43 | normal | `px-3.5 py-1.5` |
| 窗口内文字 | 13.5px / 13px / 12px / 11.5px | 窗口字体 | 400/500 | 1.5 | normal | 窗口界面五档 |

```css
:root {
  --font-sans: "Geist Variable", ui-sans-serif, system-ui, sans-serif;
  --font-display: "Plus Jakarta Sans Variable", "Geist Variable", ui-sans-serif, system-ui, sans-serif;
  --font-mock: -apple-system, BlinkMacSystemFont, var(--font-sans);
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas,
               "Liberation Mono", "Courier New", monospace;
}
body { font-family: var(--font-sans); font-size: 16px; line-height: 1.5; }
h1, h2, h3 { font-family: var(--font-display); font-weight: 600; text-wrap: balance; }
h1 { font-size: clamp(36px, 4.2vw, 60px); line-height: 1.02; letter-spacing: -0.025em; }
h2 { font-size: clamp(26px, 2.3vw, 32px); line-height: 1.16; letter-spacing: -0.022em; }
.label { font-family: var(--font-mono); font-size: 11px; text-transform: uppercase;
         letter-spacing: 0.12em; color: var(--color-extra-muted-foreground); }
```

### 间距与布局

- **容器**：`max-width: 1160px`，左右内边距 20px（<640）/ 32px（≥640）/ 56px（≥768），正文内容宽 1046px。
- **区块间距**：常规区块上边距 96px（<768）/ 128px（≥768）/ 168px（≥1024）；首段陈述 80/96/128；赞助商区块 64/96/120。
- **Header / Footer**：header 上下 16/20px；footer `pt 96/120`、`pb 48/56`。
- **网格间隙**：卡片组 12px；双列特性区 `gap-x 56px（xl 80px）/ gap-y 40px`；名称网格 `gap-x 24 / gap-y 34`；赞助商 `gap-x 40 / gap-y 36`；价值网格 `gap-x 48 / gap-y 44`；触发面板 24px。
- **行内间距**：图标与文字 4/6/8px；按钮组 12px；头部网格 24px。
- **非对称模式**：`392px + 1fr` 的"左文右图"是全页主力布局（Providers / Plugins / Support / FAQ 四处复用）。

**常见间距值**（4px 基准）：`4 · 6 · 8 · 10 · 12 · 14 · 16 · 18 · 20 · 22 · 24 · 34 · 36 · 40 · 44 · 48 · 56 · 80 · 96 · 120 · 128 · 168`。

```css
.container { width: 100%; max-width: 1160px; margin-inline: auto;
             padding-inline: 20px; }
@media (min-width: 640px)  { .container { padding-inline: 32px; } }
@media (min-width: 768px)  { .container { padding-inline: 56px; } }

.section { margin-top: 96px; }
@media (min-width: 768px)  { .section { margin-top: 128px; } }
@media (min-width: 1024px) { .section { margin-top: 168px; } }

.split { display: grid; gap: 40px; }
@media (min-width: 1024px) {
  .split { grid-template-columns: minmax(0, 392px) minmax(0, 1fr);
           column-gap: 56px; align-items: center; }
}
@media (min-width: 1280px) { .split { column-gap: 80px; } }
```

### 边框、表面与阴影

**圆角策略**：胶囊（标签、状态点）→ 20px（图解/触发面板）→ 16px（大卡）→ 14px（卡片）→ 11px（聊天气泡）→ 8px（按钮、输入、图标按钮）→ 6px（导航链接、菜单项）→ 4px（小标签）→ 3px（微型方块）。产品窗口用百分比圆角 `1.40625% / 2.45232%`（在 1336×766 下约 19px）。

**边框**：1px 为主，颜色只用两档发丝（`--color-hairline` 0.09 / `--color-hairline-strong` 0.16）；线稿图解用三档描边透明度（`.42` 主线 / `.2` 细节 / `.15` 线缆）。

**阴影系统**（仅三处）：

| Token | 值（Light） | 用法 |
|:------|:------|:------|
| `shadow-window` | `0 0 0 1px var(--color-mockup-ring), 0 24px 64px -24px var(--color-mockup-shadow)` | 产品窗口 |
| `shadow-popover` | `0 8px 24px var(--color-popover-shadow)`（大浮层用 `0 24px 64px -16px`） | 下拉、提示气泡 |
| `shadow-cursor` | `0 1px 2px rgba(0,0,0,.5)` | 演示光标 |

**纹理与图案**：无噪点、无网格背景；唯一的"图案"是线稿插图与 `stroke-dasharray` 虚线脉冲。

```css
/* 表面态：全站统一的 hover / active 三档 */
.surface-hover { background: var(--color-surface-hover); }   /* 0.043 墨色 */
.surface-active { background: var(--color-surface-active); } /* 0.078 墨色 */
.hairline { border: 1px solid var(--color-hairline); }
.hairline-strong { border: 1px solid var(--color-hairline-strong); }

/* 产品窗口 */
.window {
  border-radius: 1.40625% / 2.45232%;
  box-shadow: 0 0 0 1px var(--color-mockup-ring),
              0 24px 64px -24px var(--color-mockup-shadow);
  overflow: hidden;
}
```

---

## 组件样式与交互

### 按钮

**主按钮**（近黑实心）：

- 背景 `--color-foreground`（#18181b），文字 `--color-background`（#fff），字重 500，14px/1.43。
- 圆角 8px，内边距 `10px 16px`，图标与文字 gap 8px，高度 40px。
- 悬停：背景 → `foreground / 0.9`（`oklab(… / 0.9)`）；无位移、无阴影。
- 聚焦：`box-shadow: 0 0 0 2px var(--color-ring)`；激活：同悬停。
- 过渡：`color, background-color, border-color, outline-color, text-decoration-color, fill, stroke 150ms cubic-bezier(0.4, 0, 0.2, 1)`。

**次/描边按钮**（图标按钮）：

- 1px `--color-hairline-strong` 边框，圆角 8px，内边距 `10px 12px`，文字 `--color-foreground` 400。
- 悬停：背景 → `--color-surface-hover`；无边框色变化。

**文字箭头链接**：`inline-flex; gap 6px; font-size 14px; color: var(--color-foreground) / .85`，箭头 `size-3.5`、色 `#6b6b74`；悬停时文字与箭头转 `--color-foreground`，箭头 `translateX(2px)`（150ms）。

**禁用态**：`opacity .5; pointer-events: none`（沿用同一形状，不改配色）。

```css
.btn { display: inline-flex; align-items: center; justify-content: center; gap: 8px;
       border-radius: 8px; font-size: 14px; line-height: 1.43; font-weight: 500;
       transition: color .15s cubic-bezier(.4,0,.2,1), background-color .15s cubic-bezier(.4,0,.2,1),
                   border-color .15s cubic-bezier(.4,0,.2,1), outline-color .15s cubic-bezier(.4,0,.2,1); }
.btn-primary { background: var(--color-foreground); color: var(--color-background);
               padding: 10px 16px; }
.btn-primary:hover { background: color-mix(in oklab, var(--color-foreground) 90%, transparent); }
.btn-outline { border: 1px solid var(--color-hairline-strong); color: var(--color-foreground);
               padding: 10px 12px; font-weight: 400; }
.btn-outline:hover { background: var(--color-surface-hover); }
.btn:focus-visible, a:focus-visible, button:focus-visible, summary:focus-visible {
  outline: none; box-shadow: 0 0 0 2px var(--color-ring); }
```

### 卡片

- 底色 `--color-card`（#f5f5f6），圆角 14px，内边距 18px（评价卡 22px），**无边框、无阴影**。
- 结构：40px 图标 + 文字块（`gap 14px`）；标题 15px/500，说明 13.5px，meta 12px `#6b6b74`。
- 悬停：底色 → `--color-surface-active`（rgba(24,24,27,0.08)），150ms；聚焦：`outline: 2px solid var(--color-ring); outline-offset: 4px`。
- 机器卡/自动化卡：`rounded-[20px]` 舞台或 `bg-surface-code` 面板承载内容，卡片本身可无背景。

### 输入框

- 高度 40px，圆角 8px，1px `--color-border` 边框，底色 `--color-background`，文字 14px。
- 聚焦：边框 → `--color-foreground`，外加 `box-shadow: 0 0 0 2px var(--color-ring)`；无发光。
- 窗口内输入框（聊天框）：`rounded-[14px]`、1px `--color-mock-border`、占位色 `--color-mock-fg-muted`、底部工具行 12px 图标按钮。

### 导航

- 左：22px 图形标 + 15px/600 字标（整体是一个 `rounded-md` 链接）。
- 中：链接 14px、`px-2 py-1.5`（xl `px-2.5`）、`rounded-md`、默认 `--color-muted-foreground`；悬停文字 → `--color-foreground`、背景 → `--color-surface-hover`。
- 右：图标按钮 `h-8 rounded-lg px-2`，13px/500，色 `--color-muted-foreground`；Star 计数为 13px 等宽数字。
- 移动端（<1024px）：导航隐藏，保留字标 + 主题切换 + 菜单按钮；展开为 `rounded-lg` 浮层（`shadow-popover`）。

### 徽章/标签

- 胶囊标签（Tab）：`rounded-full`，`px-3.5 py-1.5`，13px→14px；激活态由内嵌指示器（`bg-surface-active` + `ring-1 ring-hairline-strong ring-inset`）表达，文字色 `#18181b` ↔ `#52525b`。
- 状态点：6px 圆点（`--color-dot-*`），可带 2px 背景色描边环（`0 0 0 2px var(--color-background)`）表示"离线/在线"。
- 计数徽章：`+293` 之类用 40px 圆形 `shadow-[0_0_0_1px_var(--color-hairline-strong)]` + 12px 等宽数字。
- 微标签：11px 等宽大写（见字体系统）。

### 标签页与产品窗口

- 指示器：绝对定位 `inset: 0; border-radius: 9999px`，`background: var(--color-surface-active)`，`box-shadow: inset 0 0 0 1px var(--color-hairline-strong)`；切换时用 WAAPI 播放 `transform`（translate + scaleX）340ms `cubic-bezier(0.22, 0.61, 0.36, 1)`。
- 面板：旧面板 opacity 1→0、新面板 0→1，各 340ms 同一曲线；内容以 1280×734 为基准 `transform: scale(1.04375); transform-origin: 0 0` 铺满。

### 手风琴（FAQ）

- 原生 `<details>`：展开瞬时（无高度动画），`summary` 为 `flex; justify-content: space-between; padding: 12px 0`，分隔线 1px `--color-hairline`。
- `+` 图标：`transition: rotate .15s cubic-bezier(.4,0,.2,1), color .15s …`；`details[open]` 时 `rotate: 45deg`，色 `#6b6b74` → `#18181b`；标题色 `foreground/90` → `foreground`。
- 正文 15px/1.55，`--color-muted-foreground`，上内边距 8px。

### 页脚

- 列头：11px 等宽大写（`letter-spacing: .12em`），色 `--color-extra-muted-foreground`，下边距 16px。
- 链接：`display: block; font-size: 14px; line-height: 1.43; color: var(--color-muted-foreground)`，行距 12px；悬停 → `--color-foreground`。
- 底部法律行：12px `--color-extra-muted-foreground`，含占位备案号与版权行。

---

## "大胆要素"（签名元素）

1. **三层景深林下层线稿**：far/mid/near 三层线稿 + 三档 blur（3.5px / 0.35px / 13px）+ near 层 45% 透明度，用 mask 上下渐隐并几何避让标题与产品窗口。
2. **指针拨动枝叶的弹簧物理**：rAF 循环 + 光标速度平滑（`1 − exp(−18·dt)`）+ 弹簧（`k=30`，非线性项 `(1+depth²)`）+ 角度夹取（far ±1.6° / mid ±2.6°）+ 归零阈值（`|θ|<0.004 && |v|<0.03`）后清空内联 transform。
3. **受惊飞离的蝴蝶**：停栖 → 指针 <76px 起飞（46px/s + 升力）→ 光标 >178px 持续 0.42s 换枝 → 降落（<0.9px 且 <14px/s）；翅膀逐帧重写路径，停栖时仍有 2s 周期呼吸。
4. **等距线稿图解 + 虚线脉冲**：三档描边透明度 + 6 条 `stroke-dasharray: 3 97` 脉冲（9s 线性、错相 1.7s）。
5. **1px 环 + 单一柔影的产品窗口**：全页唯一的阴影，只用来托起产品；窗口内部使用独立的 mock 表面阶梯。
6. **共享布局胶囊指示器**：指示器以 340ms `cubic-bezier(0.22, 0.61, 0.36, 1)` 同时滑动与缩放到位，面板同曲线交叉淡变。
7. **11px 等宽大写微标签**：页脚、图解、署名的统一"工程感"注脚。
8. **零滚动动效**：不加滚动入场、不加视差、不吸顶——把"动"全部留给自然物（枝叶、蝴蝶、脉冲）。

---

## 效果与动画

**运动哲学**：界面是"瞬时响应"的（150ms 状态过渡、340ms 布局切换），自然是"持续呼吸"的（10–21s 的枝叶摆动、9s 的数据脉冲、2s 的翅膀开合）。指针是唯一的"外力"：它能拨动枝叶、惊飞蝴蝶，但不能改变界面排版。所有环境动效都可在 `prefers-reduced-motion` 下整体停摆。

**交互状态矩阵**（实测）：

| 组件 | Hover | Focus | Active | 时长/缓动 |
|:------|:------|:------|:-------|:----------|
| 导航链接 | color #52525b→#18181b；bg 0→rgba(24,24,27,.043) | ring 2px rgba(24,24,27,.32) | 同 hover | 150ms cubic-bezier(.4,0,.2,1) |
| 图标按钮 / 描边按钮 | bg 0→rgba(24,24,27,.043)；color→#18181b | ring 2px | 同 hover | 150ms 同上 |
| 主按钮 | bg #18181b→foreground/90 | ring 2px | 同 hover | 150ms 同上 |
| 卡片（14px 圆角） | bg #f5f5f6→rgba(24,24,27,.08) | outline 2px offset 4px | 同 hover | 150ms 同上 |
| 页脚链接 | color #52525b→#18181b | ring 2px | 同 hover | 150ms 同上 |
| 箭头链接 | 文字/箭头 →foreground；箭头 translateX(2px) | ring 2px | 同 hover | 150ms 同上 |
| 胶囊标签 | 无（激活态由指示器表达） | ring 2px | — | 指示器 340ms cubic-bezier(.22,.61,.36,1) |
| 手风琴 `+` | — | ring 2px | rotate 0→45°、色 #6b6b74→#18181b | 150ms 同上 |

**入场与滚动驱动**：

- 入场：仅插图容器 `understory-enter`（opacity 0→1，0.9s ease-out，1 次）与蝴蝶淡入（opacity 0→.66，0.8s ease）。英雄区文案、按钮、产品窗口**无入场动画**（实测加载后 2.1s 内 opacity/transform 恒定）。
- 滚动驱动：**无**。无滚动入场、无视差、无 sticky/fixed 元素、无 `animation-timeline: scroll()`；header 随文档滚走。

**持续与签名动效**：

- **枝叶呼吸摆动（CSS）**：`rotate: calc(var(--sway) * -1) → var(--sway)` 与 `translate: 0 -0.5px → 0 0.8px`；每枝 `--sway` 0.15–0.36°、`--sway-duration` 10.7–15.6s、`--drift-duration` = sway × 1.37（14.6–21.4s）、`--sway-delay` −0.5…−11s；`ease-in-out`、`infinite alternate`；`will-change: transform`。
- **指针弹簧（rAF）**：仅在指针位于插画区（排除 header y<88、标题 ±28px、窗口 +12px）且速度 `|v| > 4px/s` 时施力；命中半径内最近的枝条受力；实测内联 `rotate(θ)` 达 −2.619°/+1.443°，单枝跨度 4.06°（mid）；指针离开后归零并清空内联 transform。
- **蝴蝶行为（rAF）**：停栖 → 起飞（<76px；初速 46px/s，−16px/s 升力；实测峰值 ≈300px/s）→ 换枝降落（>178px 持续 0.42s）→ 停栖（<0.9px 且 <14px/s）；实测一次完整飞行 (103,143) → (88.9,339.6)、朝向 −38°→−242°、约 2.3s；翅膀 `path d` 逐帧重写，停栖时约 2s 周期开合。
- **图解脉冲（CSS）**：`stroke-dashoffset: 103 → 3`（`stroke-dasharray: 3 97`，`pathLength=100`），9s linear infinite，6 条错相 `0 / −1.7 / −3.4 / −5.1 / −6.8 / −8.5s`。
- **标签指示器与面板（WAAPI）**：指示器 `transform: translate3d(x,0,0) scale(sx,1)` 从旧标签位置/尺寸收敛到新标签（实测 x −76.92px→0、scaleX 1.3525→1），340ms `cubic-bezier(0.22, 0.61, 0.36, 1)`；面板 opacity 交叉淡变同曲线；标签文字色 150ms。
- **窗口内脚本化演示（可选，仅"代码评审"面板）**：演示光标 `scale` 100ms、提示气泡与底部 toast `opacity` 340ms `cubic-bezier(0.22, 0.61, 0.36, 1)`、diff 内容逐步更新（实测 20s 内文本状态变化 13 次）。其余面板为静态。

**过渡默认**：

- 标准：`150ms cubic-bezier(0.4, 0, 0.2, 1)`（color / background-color / border-color / outline-color / text-decoration-color / fill / stroke）。
- 布局与面板：`340ms cubic-bezier(0.22, 0.61, 0.36, 1)`。
- 图标旋转：`rotate 150ms cubic-bezier(0.4, 0, 0.2, 1)`。

**关键帧动画**：

```css
@keyframes understory-enter { from { opacity: 0; } }
@keyframes understory-sway {
  from { rotate: calc(var(--sway) * -1); }
  to   { rotate: var(--sway); }
}
@keyframes understory-drift {
  from { translate: 0 -0.5px; }
  to   { translate: 0 0.8px; }
}
@keyframes machines-pulse {
  from { stroke-dashoffset: 103; }
  to   { stroke-dashoffset: 3; }
}

.understory { animation: understory-enter .9s ease-out both; }
.understory-spray {
  position: absolute; width: 0; height: 0; transform-origin: 0 0;
  will-change: transform;
  animation: understory-sway var(--sway-duration) ease-in-out var(--sway-delay) infinite alternate,
             understory-drift var(--drift-duration) ease-in-out var(--sway-delay) infinite alternate;
}
.understory-butterfly { opacity: 0; transition: opacity .8s ease; }
.understory-butterfly[data-visible] { opacity: var(--understory-butterfly-opacity); }
.machines-pulse {
  stroke-dasharray: 3 97; stroke-opacity: .62; stroke-width: 1.3;
  animation: machines-pulse 9s linear infinite;
}
```

**指针弹簧与蝴蝶的最小实现要点**（原生 rAF，无第三方库）：

```js
// 光标速度平滑：m = 1 − exp(−18·dt)，dt 夹取 1–33.3ms
const dt = Math.min(Math.max((now - last) / 1000, 0.001), 0.0333);
const m = 1 - Math.exp(-dt * 18);
vel.x += ((pos.x - lastPos.x) / dt - vel.x) * m;

// 枝条弹簧：k = 30，非线性项 (1 + depth²)，角度夹取 ±1.6 × maxSwing
spray.velocity += (-30 * spray.angle * (1 + depth * depth) - damping * spray.velocity) * dt;
spray.angle = clamp(spray.angle + spray.velocity * dt, -1.6 * maxSwing, 1.6 * maxSwing);
if (Math.abs(spray.angle) < 0.004 && Math.abs(spray.velocity) < 0.03) {
  spray.angle = 0; spray.velocity = 0; spray.el.style.transform = '';   // 交还给 CSS 摆动
} else {
  spray.el.style.transform = `rotate(${spray.angle.toFixed(3)}deg)`;
}
```

**降级**：

```css
@media (prefers-reduced-motion: reduce) {
  .understory, .understory-spray { animation: none; }
  .understory-butterfly { transition: none; }
  .machines-pulse { display: none; }
}
```

JS 侧：指针物理循环与蝴蝶行为不启动（仅保留静态插图），标签指示器与面板切换改为瞬时，窗口内演示不播放。

---

## 响应式策略

**断点哲学**：以 4px 基准的 rem 断点为主——`640px (40rem) / 768px (48rem) / 1024px (64rem) / 1280px (80rem) / 1536px (96rem)`，外加两个语义断点：`1101px`（动态插图的下限）与 `375px`（最小适配）。策略是"内容宽度不变、列数递减、字号与间距同步收缩"。

- **Header**：≥1024px 三段式网格；<1024px 隐藏中间导航，保留字标 + 主题切换 + 菜单按钮。
- **Hero**：h1 60px → 36px（<768px），副文案 18px → 16px；CTA 行在 <640px 换行为两行；插图在 <1101px 退化为静态线稿（不摆动、不响应指针），在 <768px 进一步降低不透明度。
- **产品舞台**：窗口在 <1024px 改为容器宽度并允许横向滚动（保持内部 1280px 基准的等比缩放）；胶囊标签行在 <640px 横向滚动。
- **双列特性区（392px + 1fr）**：<1024px 变为单列，标题在上、内容在下，`gap` 40px。
- **卡片网格**：3 列（≥1024px）→ 2 列（≥640px）→ 1 列；评价瀑布流同理。
- **手机外框组**：<1024px 由 3 台减为 1 台并居中；等距图解 SVG 等比缩放（`width: 100%; height: auto`）。
- **页脚**：5 列（≥1024px）→ 3 列（≥640px）→ 2 列。

**关键适配**：

- 标题：`clamp(36px, 4.2vw, 60px)`；章节标题：`clamp(26px, 2.3vw, 32px)`。
- 区块间距：168 → 128 → 96px 三档。
- 装饰元素：动态插图在 <1101px 关闭动画；蝴蝶在 <768px 隐藏。
- 容器内边距：56 → 32 → 20px。

---

## 可访问性与最佳实践

**色彩对比**（实测计算）：

- 正文 `#18181b` / `#fff` = **17.7:1**；`#52525b` / `#fff` = **7.7:1**；`#6b6b74` / `#fff` = **5.3:1**（AA 达标）。
- 卡片 `#18181b` / `#f5f5f6` ≈ **16.6:1**；深色模式 `#fafafa` / `#000` ≈ **19.8:1**、`#a1a1aa` / `#000` ≈ **8.2:1**、`#71717a` / `#000` ≈ **4.4:1**。
- **注意**：`--color-emphasis`（#a1a1aa，2.6:1）与聚焦环 `#18181b52`（在白底上混合后约 #b5b5b6，对比约 2.1:1）**不满足**非文本 3:1 要求——前者仅用于装饰性文字，后者建议在需要严格合规时提高到 `rgba(24,24,27,.55)` 或改用 `outline: 2px solid var(--color-foreground)`。

**聚焦状态**：统一 `box-shadow: 0 0 0 2px var(--color-ring)`（或卡片用 `outline: 2px solid; outline-offset: 4px`），`focus-visible` 触发；不隐藏键盘焦点。

**触控目标**：主/描边按钮高 40–42px、图标按钮 32–42px；导航链接 32px 高度偏小，触屏下建议加到 44px（`min-height: 44px`）或改为整行可点。

**运动**：`prefers-reduced-motion: reduce` 下停用全部环境动效（插图摆动、蝴蝶、脉冲、演示），保留状态色变化；`forced-colors: active` 时不渲染插图。

**语义**：手风琴用原生 `<details>/<summary>`；标签页用 `role="tablist"` + `aria-selected`；装饰性插图 `aria-hidden="true"`；图标按钮必须有 `aria-label`。

---

## 实现说明

- **组件结构**：单文件 HTML/CSS/JS，零构建。结构分层：`Token 层（:root / [data-theme=dark]）` → `基础排版` → `布局容器` → `组件` → `插图与动效`。所有组件只引用变量，禁止硬编码色值。
- **CSS 自定义属性**：页面级 Token 与产品窗口 Token（`--color-mock-*`）分离，前者控制页面，后者控制窗口内界面；主题切换只翻转 `:root` 下的变量。
- **字体加载**：`Geist`（100–900 可变）+ `Plus Jakarta Sans`（200–800 可变），`display=swap`，并提供系统字体回退；窗口内使用 `-apple-system` 优先以获得"原生应用"质感。
- **动画库**：不需要第三方库。指针弹簧与蝴蝶行为用原生 `requestAnimationFrame` + `IntersectionObserver`（仅在视口内运行）+ `pointermove`（passive）；标签指示器用 WAAPI `element.animate()`；环境动效用 CSS 关键帧。
- **性能**：`will-change: transform` 仅加在摆动枝条上；脉冲用 `stroke-dashoffset`（合成层友好）；插图 SVG 保持 `pointer-events: none`；指针循环在插图离开视口时 `cancelAnimationFrame`。
- **插图生成**：林下层线稿与等距图解用程序化 SVG（枝干贝塞尔 + 叶片轮廓 + 设备等距盒体），三层各自成 `<g>`，以便分别施加 blur 与摆动。
- **合规**：所有文案、名称、域名、模型字符串均为测试数据（如 `Demo 5 Preview`、`agent-01`、`demo.example`），页脚资质行写 `测试备案号 00000000000000`；来源 URL 仅作为本文件顶部注记保留。
