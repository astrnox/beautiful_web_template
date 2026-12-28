# Tilted-Wall-Terminal

> 来源：外部产品落地页逆向提取（源站品牌名、标识、专有文案已全部中性化；本文档与配套组件库中的示例文案、名称、命令、域名均为测试数据）。

## 基本信息

| 属性 | 值 |
|------|-----|
| 风格ID | `tilted-wall-terminal` |
| 显示名称 | Tilted Wall Terminal |
| 模式 | 深色单模式（Dark，无浅色页面主题；仅内嵌"窗口"演示支持多套外观切换） |
| 字体类型 | 无衬线（Geist）为主 + 等宽（JetBrains Mono）为辅 |
| 描述 | 近黑墨底上倾斜 3D 的"应用窗口墙"缓慢对向漂移，文案以 README 长文 + 粘性目录组织，琥珀色单点强调的开发者工具落地页风格。 |

## 布局创意 (Layout Ideas)

### Hero（首屏墙面）

- 整屏舞台：`height: min(920px, 100vh)`，`min-height: 720px`，`margin-top: -72px` 向上吃掉导航高度，底部 `1px` 发丝线收口。
- 背景层是一面**倾斜的窗口墙**：`position: absolute; inset: -30% -18% -30% 26%`，5 列 flex（`gap: 22px`），整体 `transform: perspective(2200px) rotateX(18deg) rotateY(-12deg) rotate(6deg)`，`transform-origin: 50% 40%`。每列 12 张 16:10 卡片，相邻列方向相反地做无限线性纵向漂移。
- 前景文案层 `.wall-copy` 绝对定位在左侧：`left: max(32px, calc((100vw - 1280px)/2 + 32px))`、`top: 50%; transform: translateY(-46%)`、`max-width: 600px`，`pointer-events: none`（只有链接/按钮重新开启指针事件）。
- 遮罩层 `.shade`（`pointer-events: none`）用两条线性渐变把墙面压进底色：横向从左到右由实到透明，纵向在顶部 132px 内与底部 20% 内压实。
- 文案层自上而下：H1（两行，第二行用 `--mute` 降调）→ 副文案（`max-width: 520px`）→ CTA 行（主胶囊 + 幽灵链接，`gap: 12px`）→ 平台说明行 → 三格统计数字（`gap: 34px`）。
- 右下角一枚 13px 提示语（"点击任意窗口 ↗"类语义），`right: 32px; bottom: 26px`。

### Remake（一句话换肤演示）

- 顶部 90px 留白后进入 64px 区块标题（两行，第二行降调）。
- 标题下是**右对齐的外观选择器**：`display: flex; justify-content: flex-end; gap: 6px`，左侧说明文字用 `margin-right: auto` 推到最左；每个选项是 30px 高的描边小按钮，内嵌等宽快捷键提示。
- 主体是一个 1477×831 设计稿尺寸的"应用窗口"舞台，用 `transform: scale()` 等比缩放到容器宽度；窗口底部用 `mask-image: linear-gradient(to bottom, #000 62%, transparent 98%)` 渐隐收尾，窗口背后垫一层 500px 高的径向冷光。
- 舞台上方浮着一个**指令气泡**（绝对定位、`left: 50%; top: 30%`），出现时从 `translate(-50%, 12px) scale(.98)` 过渡到 `translate(-50%) scale(1)`，用于逐字打出"改外观"的指令。

### Anywhere（多端 + 三栏注释）

- 区块头是 `grid-template-columns: 1.2fr 1fr; gap: 48px; align-items: end` 的两栏：左侧大标题，右侧 18px 说明段落，底部对齐。
- 中部是设备截图舞台（手机/平板并排，`gap: 28px`，大图 `width: min(520px, 44%)`，小图 `width: min(250px, 24%)`，圆角 30px / 22px）。
- 尾部是三栏注释 `grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 32px`，每栏只有一条 `border-top: 1px` 发丝线 + 16px 内边距，栏内结构固定为"小标题 → 等宽命令胶囊（可选）→ 说明文字"。

### Scene（代理协作剧场）

- 同样的两栏区块头 + 一个 `border-radius: 12px` 的窗口舞台（`overflow: hidden`，深阴影）。
- 舞台内部是"主面板 + 侧栏面板"的可变布局：主面板 `flex-basis: 100% → 58%`，侧栏 `0 → 42%`，用同一条弹性曲线过渡；顶部一行"关系链"chips 记录谁派出了谁。
- 舞台下方同样是三栏注释，栏内用等宽命令胶囊展示"如何发起 / 如何改派 / 如何回传"。

### Doc（README 长文 + 粘性目录）

- `display: grid; grid-template-columns: 220px minmax(0, 760px); gap: 96px; padding: 110px 0 40px`。
- 左栏 `aside` 为 `position: sticky; top: 48px` 的目录：顶部一行等宽文件名 + 发丝线，下面是"序号 + 标题"链接；当前章节序号变琥珀色。
- 右栏 `article` 是长文：每个章节 `padding-bottom: 120px`、`scroll-margin-top: 48px`；H2 前缀一个等宽 `##` 标记（24px、`#3f4248`），H3 前缀 `###`（15px）；正文 17px/1.68；代码块与终端块统一 `1px` 描边 + 10px 圆角。

### Final CTA（结尾安装区）

- `padding: 110px 0 120px`，顶部发丝线，`overflow: hidden`；右上角放一个 340px 的超大低透明度装饰剪影（`color: rgba(255,255,255,.04)`）。
- 72px 两行大标题 + 安装组件：先是"主胶囊 + 或"一行，再是"平台 tab + 命令行 + Copy 按钮"的命令框，最后是 13.5px 的补充说明行。

### Footer

- `margin-top: 120px; padding: 56px 0 64px`，顶部发丝线，`grid-template-columns: 1.4fr repeat(3, 1fr); gap: 40px`；第一列是标识 + 一句话 + 许可行，其余三列是 13px 小标题 + 链接列表（`gap: 10px`）。

---

## 完整提示词 (Full Prompt)

# 设计风格：Tilted-Wall-Terminal

## 设计哲学

### 核心原则

1. **产品即背景**：首屏不放插画、不放渐变背景，而是把"一堆真实运行中的应用窗口"倾斜着铺满舞台，让访客第一眼看到的是产品本身的密度与多样性。
2. **墨色层级代替彩色分区**：整页只有近黑底、暖白字、两个灰阶、一条发丝线和一个琥珀点缀色；层级靠亮度与 1px 描边建立，不靠色块。
3. **文案按 README 排**：主体内容是一份带目录的长文档，章节标题保留 `##` / `###` 标记，代码、终端、命令胶囊都是"可复制的一等公民"。
4. **动效只服务两件事**：让墙面保持"活着"的缓慢漂移，以及把"一次真实的操作过程"演给人看（逐字输入、面板重排、消息飞入、状态点亮）。
5. **克制即专业**：所有交互过渡落在 0.15s–0.25s；只有墙面漂移（80–124s）与剧场编排（0.4–1.6s）允许更慢。

### 视觉气质

**情感关键词**：

- *冷静的机房夜* — 近黑底 + 冷灰蓝微光，只有状态点与命令胶囊带暖色。
- *被围观的工作台* — 倾斜的窗口墙像一面贴满截图的墙，密度高但被遮罩压得很安静。
- *文档即产品* — 长文、目录、代码块构成页面骨架，读者像在读一份 README。
- *精确的克制* — 负字距大标题、1px 发丝线、tabular-nums 数字，没有一处装饰性渐变。
- *慢速的活物* — 墙面以每秒约 8–9px 的速度漂移，鼠标靠近才停下。

**此设计不是什么**：

- 不是霓虹/赛博风：没有发光描边、没有故障效果、没有饱和渐变。
- 不是玻璃拟态卡片堆：全页只有一处 `backdrop-filter`（灯箱与指令气泡），其余都是实色面。
- 不是插画驱动：没有角色、没有等距插画、没有装饰性几何图形。
- 不是营销长廊：没有价格表、没有客户 logo 墙、没有"三个卖点图标卡"套路。

### 此风格的 DNA

#### 1. 倾斜 3D 窗口墙（Hero 签名）

5 列 × 12 张 16:10 窗口卡片，整体 `perspective(2200px) rotateX(18deg) rotateY(-12deg) rotate(6deg)`，相邻列相反方向无限线性漂移（80s / 91s / 102s / 113s / 124s），鼠标悬停或聚焦时该列暂停、卡片放大到 1.05 并换上 2px 白色描边。这是全页唯一"大尺度运动"，也是风格识别度最高的一处。

#### 2. 半调标题（第二行降调）

所有大标题都是两行，第二行用 `--mute`（`#8a8e96`）而不是换色，句末带句号。H1 `96px/0.98/560/-0.045em`，区块 H2 `64px/1.02/560/-0.035em`，结尾 H2 `72px`。

#### 3. 发丝线分节

导航底边、Hero 底边、区块底边、页脚顶边、注释栏顶边、代码块描边、折叠面板分隔线全部是 `1px solid #1f2125`。页面没有卡片阴影堆叠，结构感全部来自这条线。

#### 4. README 长文 + 粘性目录

`220px` 目录 + `760px` 正文 + `96px` 间距；目录 sticky 在 `top: 48px`，序号用等宽字体、当前项变琥珀色；H2 前缀等宽 `##`。这一段占页面近一半高度，是"文档即产品"的直接体现。

#### 5. 等宽命令胶囊

注释栏与文档里的"可执行片段"统一为 `13px` 等宽、`#e8b46a` 文字、`#18191c` 底、`1px` 描边、`6px` 圆角、`3px 8px` 内边距；安装命令框则是 12px 圆角的整行容器 + 右侧 Copy 按钮。

#### 6. 状态色只出现在"运行中的东西"里

蓝（进行中 `#76a8ff`）、琥珀（需要你 `#f2a33c`）、绿（完成 `#4cc48c`）、灰（空闲 `#696a6d`）只用于窗口内的状态点、终端输出与消息气泡，页面级 UI 一律保持中性灰阶。

#### 7. 指令气泡与逐字输入

`#look-ask` 气泡（`rgba(22,23,26,.92)` + `blur(14px)` + 14px 圆角 + 等宽 15px）以 0.18s 淡入，随后按 30–65ms/字符逐字打出指令，再显示"工作中"文案，最后触发窗口换肤交叉淡入淡出。

---

## 设计 Token 系统（DNA）

### 色彩策略

**色彩聚焦**：一个近黑底 + 一个暖白前景 + 两个灰阶（正文灰 / 弱化灰）+ 一条发丝线 + 一个琥珀点缀。彩色只作为"运行状态"出现在窗口内部与终端输出里。

| Token | 值 | 用法与上下文 |
|:------|:------|:----------------|
| `background` | `#0e0f11` | 页面底色（`html`/`body`），也是遮罩渐变的基色 |
| `foreground` | `#f3f3f4` | 标题、强调文字、主按钮底色 |
| `muted` | `#8a8e96` | 正文、导航链接、标题第二行 |
| `dim` | `#5d6168` | 弱化说明、统计标签、页脚链接、目录链接 |
| `line` | `#1f2125` | 全站 1px 发丝线（导航、区块、注释栏、代码块、折叠面板） |
| `card` | `#131416` | 卡片/面板底（备用层级） |
| `amber` | `#e8912a` | 唯一强调色：目录当前序号、需要人工处理的状态 |
| `surface-1` | `#121315` | 代码块 / 安装命令行底色 |
| `surface-2` | `#18191c` | 行内代码、命令胶囊底色 |
| `surface-3` | `#1b1d21` | 选中态按钮底（外观选项、Copy 按钮、安装 tab） |
| `border-strong` | `#2b2e33` | 选中态按钮描边 |
| `code-fg` | `#d6d8dd` | 行内代码文字 |
| `pre-fg` | `#c9cbd0` | 代码块正文 |
| `note-code` | `#e8b46a` | 注释栏命令胶囊文字 |
| `syn-dim` | `#62666e` | 终端/代码中的注释、提示 |
| `syn-blue` | `#76a8ff` | 语法高亮蓝 / "进行中"状态 |
| `syn-amber` | `#f2a33c` | 语法高亮琥珀 / "需要你"状态 |
| `syn-green` | `#4cc48c` | 语法高亮绿 / "完成"状态 |
| `syn-orange` | `#d97757` | 语法高亮橙 / "工作中"文案 |
| `toc-num` | `#3f4248` | 目录序号与 `##` 标记（故意低对比） |
| `ring` | `rgba(255,255,255,.10)` | 窗口/卡片 1px 外环（用 `box-shadow: 0 0 0 1px` 实现） |
| `ring-strong` | `rgba(255,255,255,.09)` | 舞台窗口外环 |
| `overlay` | `rgba(6,7,8,.92)` | 灯箱底色（配 `backdrop-filter: blur(10px)`） |
| `bubble` | `rgba(22,23,26,.92)` | 指令气泡底色（配 `backdrop-filter: blur(14px)`） |
| `watermark` | `rgba(255,255,255,.04)` | 结尾区超大装饰剪影 |

**内嵌窗口主题（演示用，可整套替换）**：

| Token | 值 | 用法 |
|:------|:------|:------|
| `win-bg` | `#17191d` | 窗口内容区底 |
| `win-chrome` | `#101114` | 窗口侧栏 / 标签栏底 |
| `win-canvas` | `#131518` | 窗口整体底 |
| `win-fg` | `#eeeeef` | 窗口主文字 |
| `win-tfg` | `#d2d4d9` | 终端文字 |
| `win-muted` | `#98999b` | 窗口次级文字 |
| `win-dim` | `#696a6d` | 窗口弱化文字 |
| `win-raised` | `#2c2e31` | 选中标签底 |
| `win-hover` | `rgba(255,255,255,.055)` | 悬停底 |
| `win-selected` | `rgba(255,255,255,.09)` | 选中行底 |
| `win-border` | `rgba(255,255,255,.094)` | 窗口内 1px 描边 |
| `win-accent` | `#96b2d7` | 焦点面板描边 |

**签名渐变**：

```css
/* Hero 遮罩：横向由实到透 + 纵向顶/底压实 */
background:
  linear-gradient(90deg, var(--bg) 0%, rgba(14,15,17,.95) 30%, rgba(14,15,17,.35) 48%, rgba(14,15,17,0) 60%),
  linear-gradient(180deg, var(--bg) 0, var(--bg) 132px, rgba(14,15,17,0) 260px, rgba(14,15,17,0) 80%, var(--bg) 100%);

/* 窗口舞台背后的冷光 */
background: radial-gradient(50% 60% at 50% 30%, rgba(120,140,190,.14), rgba(0,0,0,0) 70%);

/* 窗口底部渐隐（mask） */
mask-image: linear-gradient(to bottom, #000 62%, transparent 98%);
```

### 字体系统

**字体配对**：

- **展示 / UI 字体**：`Geist`（可变字重 100–900），回退 `system-ui, sans-serif` — 负字距大标题与全部界面文字。
- **等宽字体**：`JetBrains Mono`（可变字重 100–800），回退 `ui-monospace, monospace` — 终端、代码、命令胶囊、目录序号、快捷键、统计数字对齐。
- **字重策略**：只用 400 / 500 / 560 / 600。标题统一用**非整百字重 560**（可变字体中间值），是此风格标题手感的关键。

**字号阶梯与用法**：

| 元素 | 尺寸 | 字体 | 字重 | 字距 | 备注 |
|:--------|:-----|:-----|:-------|:---------|:------|
| Hero H1 | `clamp(52px, 7vw, 96px)`（1440 下 96px） | Geist | 560 | `-0.045em`（-4.32px） | 行高 `0.98`，第二行 `--mute` |
| 区块 H2（Remake） | `clamp(36px, 4.8vw, 64px)` | Geist | 560 | `-0.035em` | 行高 `1.02` |
| 区块 H2（结尾） | `clamp(44px, 5.4vw, 72px)` | Geist | 560 | `-0.035em` | 行高 `1.02` |
| 文档 H2 | `34px` | Geist | 560 | `-0.025em` | 行高 `1.1`，前缀等宽 `##`（24px） |
| 文档 H3 | `20px` | Geist | 560 | `-0.015em` | 前缀等宽 `###`（15px） |
| Hero 副文案 | `19px` | Geist | 400 | normal | 行高 `1.55`，`max-width: 520px` |
| 区块头说明 | `18px` | Geist | 400 | normal | 行高 `1.6` |
| 文档正文 / 列表 | `17px` | Geist | 400 | normal | 行高 `1.68` |
| 导航品牌 | `17px` | Geist | 600 | `-0.01em` | 图标 `24px` + `gap: 10px` |
| 注释栏标题 | `16px` | Geist | 500 | normal | 栏内 `gap: 10px` |
| 注释栏说明 | `14.5px` | Geist | 400 | normal | 行高 `1.55` |
| 导航链接 / 页脚 | `14px` | Geist | 400 | normal | 链接 `gap: 28px` |
| 平台说明行 | `14.5px` | Geist | 400 | normal | `--dim` |
| 统计数字 | `34px` | Geist | 560 | `-0.03em` | `font-variant-numeric: tabular-nums` |
| 统计标签 | `13.5px` | Geist | 400 | normal | `--dim` |
| 主按钮 | `14px` | Geist | 500 | normal | 高 44px（Hero）/ 34px（导航） |
| 目录 | `14px` | Geist | 400 | normal | 序号 `12px/20px` 等宽 |
| 外观选项 / 提示语 | `13px` | Geist | 400 | normal | 选项内 `kbd` 为 `11px` 等宽 |
| 行内代码 | `14px` | JetBrains Mono | 400 | normal | `padding: 1px 6px` |
| 代码块 | `13.5px` | JetBrains Mono | 400 | normal | 行高 `1.75` |
| 命令胶囊 | `13px` | JetBrains Mono | 400 | normal | `padding: 3px 8px` |
| 安装命令行 | `13px` | JetBrains Mono | 400 | normal | 单行不换行，横向滚动 |
| 窗口内终端 | `13.75px` | JetBrains Mono | 400 | normal | 行高 `21.5px`，`padding: 12px 14px` |
| 窗口内界面 | `13px` | Geist | 400 | normal | 行高 `1.25` |
| 页脚小标题 | `13px` | Geist | 500 | normal | `--fg` |

### 间距与布局

- **容器宽度**：`.wrap { max-width: 1280px; margin: 0 auto; padding: 0 32px; }` → 1440 视口下内容宽 `1216px`。
- **区块间距**：Hero `min(920px, 100vh)`；Remake `padding-top: 90px`；Scene/Anywhere `padding: 110px 0 40px`；Doc `padding: 110px 0 40px`；结尾 `padding: 110px 0 120px`；页脚 `margin-top: 120px; padding: 56px 0 64px`。
- **网格间隙**：窗口墙列间 `22px`、列内卡片 `20px`（`--wall-gap`）；区块头 `48px`；三栏注释 `32px`；Doc 目录与正文 `96px`；页脚 `40px`；导航链接 `28px`；统计 `34px`；CTA `12px`。
- **非对称模式**：Hero 文案左对齐压在墙面左 1/3；区块头 `1.2fr / 1fr`；页脚 `1.4fr + 3 × 1fr`；文档 `220px + 760px` 固定列。
- **常见间距阶梯**：`4 / 6 / 8 / 10 / 12 / 14 / 16 / 18 / 20 / 22 / 26 / 28 / 32 / 34 / 36 / 48 / 56 / 64 / 70 / 90 / 96 / 110 / 120`。

### 边框、表面与阴影

**圆角策略**：胶囊 `999px`（按钮）→ `14px`（指令气泡）→ `12px`（窗口舞台、灯箱图、安装命令行）→ `10px`（墙面卡片、代码块）→ `8px`（外观选项）→ `7px`（安装 tab、Copy）→ `6px`（命令胶囊）→ `5px`（行内代码）→ `4px`（统计链接焦点框）。窗口内元素更小：`5–8px`。

**边框**：全站只有 `1px solid`。结构线用 `--line`（`#1f2125`），选中态用 `#2b2e33`，窗口内用 `rgba(255,255,255,.094)`；焦点面板用 `var(--win-accent)`。

**阴影系统**（几乎只用"外环 + 深投影"这一种组合）：

| Token | 值 | 用法 |
|:------|:------|:------|
| `tile` | `0 0 0 1px rgba(255,255,255,.10), 0 20px 50px -10px rgba(0,0,0,.8)` | 墙面卡片常态 |
| `tile-hover` | `0 0 0 2px #fff, 0 30px 70px -10px rgba(0,0,0,.9)` | 墙面卡片悬停 |
| `window` | `0 0 0 1px rgba(255,255,255,.09), 0 40px 120px -30px rgba(0,0,0,.6)` | 演示窗口 |
| `stage` | `0 0 0 1px rgba(255,255,255,.09), 0 50px 120px -40px rgba(0,0,0,.85)` | 剧场舞台 |
| `crop` | `0 0 0 1px rgba(255,255,255,.09), 0 30px 70px -30px rgba(0,0,0,.7)` | 文档内截图 |
| `bubble` | `0 0 0 1px rgba(255,255,255,.12), 0 30px 80px rgba(0,0,0,.55)` | 指令气泡 |
| `lightbox-img` | `0 0 0 1px rgba(255,255,255,.10), 0 40px 120px rgba(0,0,0,.8)` | 灯箱大图 |
| `msg` | `0 10px 30px rgba(0,0,0,.5), 0 0 24px rgba(242,163,60,.25)` | 剧场消息气泡 |
| `pill-glow` | `0 0 24px rgba(255,255,255,.2)` | 主按钮悬停 |
| `arrow` | `0 0 0 1px rgba(255,255,255,.14)` | 灯箱圆形箭头 |

**纹理与图案**：无噪点、无点阵、无网格纹理。唯一的"图案"是窗口卡片本身与结尾区 `rgba(255,255,255,.04)` 的超大剪影。

---

## 组件样式与交互

### 导航

- `height: 72px`，`display: flex; align-items: center; justify-content: space-between`，底部 `1px` 发丝线，`position: relative; z-index: 3`（不吸顶）。
- 品牌：图标 `24px`（`border-radius: 6px`）+ 名称 `17px/600/-0.01em`，`gap: 10px`。
- 中间链接组：`font-size: 14px; gap: 28px; color: var(--mute)`；悬停或当前项 → `--fg`。
- 右侧：弱化链接（`--dim`）+ 文字链接（`--mute`）+ 主胶囊按钮，`gap: 18px`。
- ≤860px：中间链接组与右侧弱化链接隐藏，保留品牌与主胶囊。

### 按钮

**主按钮（胶囊）**：

- 背景 `--fg`（`#f3f3f4`），文字 `#0e0f11`，字重 500，`border-radius: 999px`，`border: none`。
- 尺寸：Hero 版 `height: 44px; padding: 0 20px; font-size: 14px`；导航版 `height: 34px; padding: 0 14px`；结尾安装版 `height: 46px; padding: 0 24px; font-size: 16px`。
- 悬停 / 聚焦：背景 `#fff`，`box-shadow: 0 0 24px rgba(255,255,255,.2)`，`transform: translateY(-1px)`，过渡 `background .15s, box-shadow .15s, transform .15s`。
- 焦点环（Hero 内）：`outline: 2px solid #fff; outline-offset: 4px`。
- 按下：源站未定义独立 `:active` 样式（保持悬停态）。

**幽灵链接按钮**：

- 文字 `--mute`，内联箭头 `span.arrow`；悬停 / 聚焦文字变 `#fff`，箭头 `transform: translate(3px)`，过渡 `color .15s` / `transform .15s`。

**描边小按钮（外观选项 / 安装 tab / Copy）**：

- 常态：`height: 30px; padding: 0 12px; border: 1px solid var(--line); border-radius: 8px; background: transparent; color: var(--mute)`；内嵌 `kbd` 为 `11px` 等宽 `--dim`。
- 悬停：文字 `--fg`。
- 选中：背景 `#1b1d21`、描边 `#2b2e33`、文字 `--fg`（安装 tab 选中态只加描边）。
- Copy 按钮：`height: 30px; padding: 0 12px; border-radius: 7px; border: 1px solid #2b2e33; background: #1b1d21; color: var(--fg); font-size: 13px`；点击后文案切到"已复制"并保持 1400ms（源站无悬停样式变化）。

**禁用态**（组件库补充）：`opacity: .45; pointer-events: none`，保持同一胶囊/描边外形。

### 统计数字

- 容器 `display: flex; gap: 34px; margin-top: 48px`；每格最小宽 `85px`。
- 数字 `34px/560/-0.03em`，`tabular-nums`；标签 `13.5px` `--dim`。
- 悬停 / 聚焦：整格 `translateY(-1px)`，数字与标签同时变 `#fff`；焦点环 `2px solid #fff; outline-offset: 6px`。
- 加载时从目标值的 60% 计数到目标值（1600ms，三次缓出）。

### 墙面卡片（Tile）

- `aspect-ratio: 16 / 10; border-radius: 10px; overflow: hidden; background: #111; cursor: zoom-in`。
- 常态阴影 `tile`；过渡 `transform .25s, box-shadow .25s`。
- 悬停：`scale(1.05)` + `tile-hover` 阴影；所在列暂停漂移。
- 键盘可达：`tabindex="0"`，聚焦时该列同样暂停；点击打开灯箱。

### 窗口舞台与演示窗口

- 舞台容器：`border-radius: 12px; overflow: hidden` + `stage` 阴影；内部按设计稿尺寸渲染后用 `transform: scale(k)`（`transform-origin: 0 0`）等比缩放，容器高度由脚本设为 `设计稿高度 × k`。
- 窗口本体：`border-radius: 12px`，`box-shadow: 0 0 0 1px rgba(255,255,255,.08), 0 40px 120px -30px rgba(0,0,0,.6)`，`transition: opacity .35s`；换肤时旧窗口加 `off` 类淡出、新窗口淡入（交叉淡入淡出）。
- 窗口内部：侧栏 `268px`、标签栏 `42px`、面板头 `30px`、状态栏 `28px`，面板 `1px` 描边 + `10px` 圆角，焦点面板描边换 `win-accent`。

### 指令气泡

- `display: flex; align-items: center; gap: 12px; padding: 16px 18px; border-radius: 14px; background: rgba(22,23,26,.92); backdrop-filter: blur(14px)` + `bubble` 阴影，字体 `15px` 等宽。
- 提示符 `❯` 用 `#6f737b`；光标块 `8px × 17px` 实心 `#eee`；"工作中"文案 `#d97757`。
- 出现：`.show` → `opacity: 1; transform: translate(-50%) scale(1)`；过渡 `opacity .18s, transform .18s`。

### 卡片与三栏注释

- 每栏：`display: flex; flex-direction: column; gap: 10px; padding-top: 16px; border-top: 1px solid var(--line)`。
- 结构：小标题（`16px/500`）→ 命令胶囊（可选）→ 说明（`14.5px/1.55` `--mute`）。
- 注释栏内的链接：文字 `--fg` + `border-bottom: 1px solid #3a3d43`，悬停边框变 `--fg`。

### 输入框（组件库补充，源站无独立输入组件）

- 与安装命令行同源：`background: #121315; border: 1px solid var(--line); border-radius: 10px; padding: 12px 14px; font: 13px/1.6 JetBrains Mono`；占位符 `--dim`。
- 聚焦：`border-color: #2b2e33` + `outline: 2px solid #fff; outline-offset: 2px`（与全站白色焦点环一致）。
- 错误态：描边换 `#d97757`，辅助文字 `#d97757`。

### 徽章 / 标签

- 状态徽章（窗口内）：`height: 18px; padding: 0 6px; border-radius: 5px; background: rgba(242,163,60,.15); color: #f2a33c; font-size: 10.5px; font-weight: 600`。
- 关系链 chip（剧场顶栏）：`height: 30px; padding: 0 10px; border-radius: 8px; background: #2c2e31; border: 1px solid rgba(255,255,255,.094)`，内嵌等宽 ID。
- 页面级标签：`13px`、`padding: 2px 8px`、`border-radius: 6px`、`border: 1px solid var(--line)`、文字 `--mute`。

### 代码与终端块

- 行内代码：`14px` 等宽、`#d6d8dd`、`background: #18191c`、`border: 1px solid var(--line)`、`border-radius: 5px`、`padding: 1px 6px`。
- 代码块：`padding: 18px 20px; margin-top: 26px; background: #121315; border: 1px solid var(--line); border-radius: 10px; font: 13.5px/1.75 JetBrains Mono; color: #c9cbd0; white-space: pre; overflow-x: auto`。
- 终端块追加行事件：新增行用 `evin` 动画（`0.4s ease`，从 `opacity: 0; transform: translate(-6px)` 进入）。
- 列表项标记：`::marker` 用等宽字体 `#4a4d53`。

### 安装命令框

- 容器：`border: 1px solid var(--line); border-radius: 12px; background: #121315`；tab 行 `padding: 6px; gap: 2px; border-bottom: 1px solid var(--line)`；命令行 `display: flex; align-items: center; gap: 14px; padding: 14px 14px 14px 18px`。
- 命令文本 `13px` 等宽、`#d6d8dd`、单行横向滚动（隐藏滚动条）；右侧 Copy 按钮固定不收缩。
- 结尾区紧凑变体：外框去边框与底色，tab 行去分隔线，选中 tab 改为描边，命令行保留完整描边圆角框。

### 折叠面板（FAQ）

- `details` 顶部 `1px` 发丝线，最后一项补底线；`summary` 去默认三角，`display: flex; justify-content: space-between; padding: 18px 0; font-size: 17px; font-weight: 500; color: var(--fg)`。
- 右侧 `::after` 内容为等宽 `+`（`20px`，`--dim`），`transition: transform .2s`；展开时 `rotate(45deg)`。
- 展开内容：正文 `17px/1.68` `--mute`，`padding: 0 0 20px`。

### 灯箱

- `<dialog>` 全屏：`background: rgba(6,7,8,.92); backdrop-filter: blur(10px); z-index: 50; display: grid; place-items: center`；打开时锁定页面滚动。
- 图片：`width: min(1400px, 88vw)`，`max-height: 78vh`，`border-radius: 12px`，`cursor: zoom-out`，`lightbox-img` 阴影。
- 说明行：`15px` `--mute`，`gap: 14px`，标题用 `--fg`；计数用等宽。
- 两侧箭头：`56px` 圆形，`background: rgba(30,31,34,.9)`，`arrow` 阴影，`position: fixed; top: 50%`；支持键盘左右方向键切换，`Esc` 关闭。

### 页脚

- `display: grid; grid-template-columns: 1.4fr repeat(3, 1fr); gap: 40px; font-size: 14px`。
- 第一列：标识 `32px`（`border-radius: 8px`）+ 名称（`--fg`）+ 一句话 + 许可行（`--dim`）。
- 其余列：`h4` `13px/500` `--fg` `margin-bottom: 14px`；列表 `gap: 10px` `--dim`，悬停 `--fg`。
- ≤860px：两列。

---

## "大胆要素"（签名元素）

1. **倾斜 3D 窗口墙**：`perspective(2200px) rotateX(18deg) rotateY(-12deg) rotate(6deg)` 的 5 列卡片墙，相邻列反向无限线性漂移（80/91/102/113/124s），悬停/聚焦暂停当前列。
2. **悬停放大 + 白环**：卡片 `scale(1.05)` 并把 1px 灰环换成 2px 纯白环，阴影同时加深，是全页唯一的"高光"反馈。
3. **半调双行标题**：大标题第二行统一用 `--mute`，句末句号，负字距 `-0.035em ~ -0.045em`，字重 560。
4. **README 长文 + 粘性目录**：`220px / 760px / 96px` 三段式，目录 sticky 且序号随滚动点亮为琥珀色，章节标题保留 `##` 标记。
5. **指令气泡 + 逐字输入 + 换肤交叉淡入**：0.18s 气泡淡入 → 30–65ms/字符逐字打出 → "工作中" 950ms → 旧窗口淡出 / 新窗口淡入（0.35s）→ 450ms 后气泡收起。
6. **剧场式代理编排**：主面板 `100% → 58%` 与侧栏 `0 → 42%` 用 `0.6s cubic-bezier(.2,.8,.2,1)` 重排；消息气泡 `0.85s cubic-bezier(.45,0,.2,1)` 从一个面板飞进另一个面板的输入区，落地行高亮 `1.6s` 琥珀渐隐。
7. **发丝线结构 + 外环阴影**：全站 1px `#1f2125` 分隔线，立体感只来自 `0 0 0 1px rgba(255,255,255,.09)` 外环加深投影。
8. **状态色只在"运行中的东西"里**：蓝/琥珀/绿/灰四色只出现在窗口内部状态点、终端输出与消息气泡，页面骨架保持无彩。

---

## 效果与动画

**运动哲学**：慢的更慢（墙面 80–124s 线性漂移），快的极快（交互 0.15–0.25s），中速只留给"演示真实过程"的编排（0.35–1.6s）。没有弹性过冲，没有弹跳；曲线偏好 `cubic-bezier(.2,.8,.2,1)`（快出慢收）与线性。

**交互状态矩阵**（实测，1440×900，`prefers-reduced-motion: no-preference`）：

| 组件 | Hover | Focus | Active | 时长/缓动 |
|:------|:------|:------|:-------|:----------|
| 导航文字链接 | `--mute` → `--fg` | 默认焦点环（源站未定制） | 无 | `all`（即时） |
| 导航主胶囊 | 背景 `#f3f3f4` → `#fff` | 默认焦点环 | 无 | `all` |
| Hero 主胶囊 | 背景 `#fff` + `0 0 24px rgba(255,255,255,.2)` + `translateY(-1px)` | 同 hover + `outline: 2px solid #fff; offset: 4px` | 无独立样式 | `background/box-shadow/transform .15s ease` |
| 幽灵链接 | 文字 → `#fff`，箭头 `translate(3px)` | 同 hover | 无 | `color .15s` / `transform .15s` |
| 平台说明链接 | `--dim` → `#fff` | 同 hover | 无 | `color .15s` |
| 统计数字格 | `translateY(-1px)`，数字与标签 → `#fff` | 同 hover + `outline: 2px solid #fff; offset: 6px` | 无 | `transform .15s` / `color .15s` |
| 墙面卡片 | `scale(1.05)` + 2px 白环 + 更深投影；所在列 `animation-play-state: paused` | 聚焦同样暂停该列 | 点击打开灯箱 | `transform .25s, box-shadow .25s` |
| 外观选项 | 文字 → `--fg` | 默认焦点环 | 选中态背景 `#1b1d21` + 描边 `#2b2e33` | `all` |
| 目录链接 | `--dim` → `--mute` | 默认焦点环 | 当前项 `--fg`，序号 `#e8912a` | `color .2s` |
| 文档内链接（`.more`） | 下划线 `#3a3d43` → `--fg` | 默认焦点环 | 无 | `all` |
| Copy 按钮 | 无样式变化 | 默认焦点环 | 文案切换为"已复制"，1400ms 后复原 | 无过渡 |
| 折叠面板 summary | 无样式变化（`cursor: pointer`） | 默认焦点环 | 展开：`+` 旋转 `45°` | `transform .2s` |
| 页脚链接 | `--dim` → `--fg` | 默认焦点环 | 无 | `all` |
| 窗口内列表行 / 标签 | 底色 `rgba(255,255,255,.055)` | — | 选中底色 `rgba(255,255,255,.09)` | 无过渡 |

**入场与滚动驱动**：

- 墙面漂移（持续，非入场）：`animation: up|down var(--d) linear infinite`，`--d` 依次为 `80s / 91s / 102s / 113s / 124s`，行程 `translateY(calc(-50% - var(--wall-half-gap, 10px)))`；实测相邻列方向相反、速度约 8–9 px/s。悬停 / 聚焦 / 触摸时该列暂停，移开后恢复（实测暂停期间 `translateY` 不变，恢复后继续变化）。
- 统计数字计数（入场）：页面脚本就绪后把数字设为目标值的 60%，再用 rAF 三次缓出（`1 - (1 - t)³`）在 1600ms 内到目标值；后续若数据更新，再以 900ms 过渡到新值（实测 1.02s 时为 61% 值，2.5s 收敛）。
- 目录高亮（滚动驱动）：`IntersectionObserver` + `rootMargin: -35% 0px -60% 0px`，命中章节时切换 `.on`；目录 `position: sticky; top: 48px`（实测滚动中 `top` 恒为 48px）。
- 剧场首播（滚动触发）：`IntersectionObserver` 阈值 `0.25` 触发一次，播完停在最后一帧，滚动不会重播；点 Restart 才重播，重播时整体 `opacity` 0.4s 淡出 → 重建 → 0.4s 淡入（实测 0.45s 归零、0.89s 恢复）。
- 无视差：Hero 文案 `transform` 在任意滚动位置保持不变，导航不吸顶（`position: relative`）。

**持续与签名动效**：

- 指令气泡逐字输入：出现 `0.18s` → 250ms 停顿 → 30–65ms/字符逐字打出（实测约 47ms/字符）→ 400ms 停顿 → 显示"工作中"文案 950ms → 调用换肤（旧窗口 `off` 淡出 0.35s、新窗口淡入 0.35s，交叉进行）→ 450ms 后气泡收起（实测整段约 4.2s）。
- 剧场面板重排：主面板 `flex-basis: 100% → 58%`、侧栏 `0 → 42%`，`transition: flex-basis .6s cubic-bezier(.2,.8,.2,1)`。
- 剧场子面板 / 子 chip 入场：`panein .5s cubic-bezier(.2,.8,.2,1)`（从 `opacity: 0; translateX(24px)`）、`kidin .45s cubic-bezier(.2,.8,.2,1)`（从 `opacity: 0; translateX(-10px)`）。
- 剧场消息气泡飞行：`transform .85s cubic-bezier(.45,0,.2,1)`，起点 `scale(.6)`、终点 `scale(1)`，飞行 900ms 后移除（实测气泡为 `#2a2116` 底 + `#f2a33c` 描边与文字 + 999px 圆角）。
- 落地行高亮：`notein 1.6s ease`，背景从 `rgba(242,163,60,.28)` 渐隐到常态（实测背景值随时间衰减）。
- 终端光标闪烁：`hwblink 1s steps(1) infinite`（CSS 规则实测存在；采样时刻窗口内无空输入光标，运行时闪烁为推断）。
- 进行中转圈：`hwspin 900ms linear infinite`，12×12px，颜色 `#76a8ff`（实测旋转矩阵随时间变化）。
- 文字微光：`hwshim 1.6s linear infinite`，`background-size: 200% 100%` + `background-clip: text`（CSS 规则实测存在；采样时刻元素未出现，运行时效果为推断）。
- 终端逐字打字：22–52ms/字符；流式输出 28–68ms/词；可见时每 60ms 重绘一次。

**过渡默认**：

- 颜色：`color .15s ease`
- 按钮：`background .15s, box-shadow .15s, transform .15s`
- 墙面卡片：`transform .25s, box-shadow .25s`
- 目录：`color .2s`
- 演示窗口：`opacity .35s ease`
- 指令气泡：`opacity .18s ease, transform .18s ease`

**关键帧动画**：

```css
@keyframes up   { from { transform: translateY(0); }
                  to   { transform: translateY(calc(-50% - var(--wall-half-gap, 10px))); } }
@keyframes down { from { transform: translateY(calc(-50% - var(--wall-half-gap, 10px))); }
                  to   { transform: translateY(0); } }
@keyframes kidin   { from { opacity: 0; transform: translateX(-10px); } }
@keyframes panein  { from { opacity: 0; transform: translateX(24px); } }
@keyframes notein  { from { background: rgba(242,163,60,.28); } to { background: var(--ubg); } }
@keyframes evin    { from { opacity: 0; transform: translate(-6px); } }
@keyframes hwspin  { to { transform: rotate(360deg); } }
@keyframes hwblink { 50% { opacity: 0; } }
@keyframes hwshim  { from { background-position: 100% 0; } to { background-position: -100% 0; } }
```

**降级**：`prefers-reduced-motion: reduce` 下墙面列动画关闭（`animation: none`）、墙面卡片 / 指令气泡 / 统计的过渡关闭、计数直接显示目标值、指令气泡跳过逐字输入并立即换肤；窗口内部的终端闪烁、转圈与剧场编排仍会播放（源站只做了部分降级，组件库实现时建议把窗口内持续动画一并降级）。

---

## 响应式策略

**断点哲学**：三个断点管三件事——`860px` 管导航与首屏墙面（桌面 3D 墙换成无透视的移动墙），`960px` 管多栏网格（全部塌成单列并隐藏目录），`1441px` 起把遮罩渐变改成跟随文案左边界。

- **Hero**：≤860px 高度改为 `max(900px, calc(100svh - 72px))`、`margin-top: 0`；文案层改为 `top: 0; left: 0; transform: none; padding: 54px 24px 0`；H1 `clamp(48px, 9vw, 72px)`（390 视口实测 48px）；副文案 17px；CTA 允许换行；统计 `margin-top: 30px; gap: 28px`，数字 28px；桌面墙隐藏、移动墙显示（`inset: 260px -70px -120px`、`gap: 12px`、`--wall-gap: 12px`、`--wall-half-gap: 6px`、无 3D 变换、卡片圆角 7px、`touch-action: pan-y`，触摸时暂停该列）；遮罩改为纵向渐变。
- **Remake**：≤860px `padding-top: 64px`；外观选择器改为左对齐、说明文字独占一行；指令气泡 `width: 94%; padding: 10px; font-size: 11px`。
- **Anywhere / Scene**：≤960px 区块头与三栏注释都变单列；`crop.narrow` 取消最大宽度。
- **Doc**：≤960px 变单列、`gap: 0`，目录隐藏。
- **Footer**：≤860px 变两列。
- **灯箱**：≤860px 图片 `width: 96vw`，箭头移到底部 `bottom: 24px`、尺寸 44px。

**关键适配**：

- 标题尺寸全部用 `clamp()` 连续缩放，不做跳变。
- 墙面从"3D 倾斜 + 5 列"降级为"无透视 + 3 列 + 触摸暂停"，保留漂移与悬停语义。
- 装饰性元素（超大剪影、目录）优先隐藏，功能性元素（CTA、命令框）保留。

---

## 可访问性与最佳实践

**色彩对比**（以 `#0e0f11` 为底实测）：`--fg` 17.3:1、`--mute` 5.8:1、`--amber` 7.8:1、行内代码 13.5:1、代码块 11.8:1、命令胶囊 10.2:1；`--dim`（`#5d6168`）仅 3.1:1，低于 AA 正文要求，只可用于大字号或非关键说明；目录序号 `#3f4248`（1.9:1）属故意弱化，必须保证当前项同时有颜色与字重变化之外的提示（如琥珀色 + `--fg` 文字）。

**聚焦状态**：Hero CTA `outline: 2px solid #fff; outline-offset: 4px`，统计链接 `outline: 2px solid #fff; outline-offset: 6px`；其余链接沿用浏览器默认焦点环（实测为 1px 自动色），实现时建议统一为白色 2px 环以保持一致。鼠标点击不显示焦点环（`:focus:not(:focus-visible) { outline: none }`）。

**触控目标**：Hero 主胶囊 44px、结尾安装胶囊 46px、导航胶囊 34px、外观选项 30px、Copy 30px、安装 tab 26px。移动端建议把 30px 以下控件提到 40px。

**运动**：墙面漂移、计数、逐字输入、剧场编排都必须提供 `prefers-reduced-motion` 降级；墙面卡片必须可键盘聚焦并能用键盘打开灯箱；灯箱需支持 `Esc` 与左右方向键。

---

## 实现说明

- **组件结构**：单文件 HTML + `:root` Token + 原生 JS，零构建。页面骨架 = `nav` + `header.hero`（墙 + 遮罩 + 文案层）+ 若干 `section` + `div.doc`（`aside.toc` + `article.md`）+ `footer`。
- **CSS 自定义属性**：页面级 8 个 Token（`--bg/--fg/--mute/--dim/--line/--card/--amber`）加派生表面色；窗口主题单独一组 `--win-*`，通过给窗口根元素切换类名整套换肤。
- **字体加载**：`Geist`（100–900 可变）+ `JetBrains Mono`（100–800 可变），用 `display=swap`；标题字重取 560。
- **动画实现**：墙面用 CSS `@keyframes` + `--d` 变量；计数用 rAF；逐字输入、剧场编排用 `async/await + setTimeout`；目录高亮用 `IntersectionObserver`（`rootMargin: -35% 0px -60% 0px`）；灯箱用 `<dialog>` + `showModal()`。
- **图片策略**：墙面卡片与设备截图用代码绘制的窗口/设备模型（无外部位图依赖），需要位图时使用项目统一的文生图接口并等待真实图片就绪后再引用，禁止占位图。
- **性能**：墙面列使用 `will-change: transform`；窗口舞台用 `transform: scale()` 而非重排；剧场只在可见时重绘。
