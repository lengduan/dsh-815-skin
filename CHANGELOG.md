## 0.1.56 — 2026-12-07

修会话正文里整段文字被宿主解析成数学公式后从气泡右边框画出去（用户报「修复一下，这个会话的内容显示溢出了」，截图箭头指向「排查 CommandCode 用量偏差」会话里「单价确认……」那段助手文本）。

- 根因不是气泡宽度，也不是锚点漂移：那段文字里的 `$100` 触发 markdown 数学解析，从 `$` 起到下一个 `$` 前的整段被包进 KaTeX。`.katex` 是 inline 元素且按 nowrap 排版，`overflow` 对 inline 无效，公式就一路排到容器外。实测该段公式宽 **1275px**、助手气泡内容宽 **674px**，右缘超出气泡边框 **582px**，文字直接画在画面上
- 修法是给公式自身限宽并允许横向滚动：`display: inline-block` + `max-width: 100%` + `overflow-x: auto`（`overflow-y: hidden` 只压掉第二条滚动条；公式盒高由内容撑开，实测内部子元素落在 0~盒高，不裁字）；块级公式 `.katex-display` 同法
- 修后实测（本机桌面客户端 GUI 1600x900，同一会话）：公式宽 **674px**、右缘在框内（**-19px**），`scrollWidth 1275 / clientWidth 674`；选择器 `body[data-dsh-815] [class*='markdown'] .katex` 命中 **5**，计算 `display` 为 `inline-block`；前后中文基线不动
- 锚点：D 级 `[class*='markdown']` 收到正文容器、B 级 `body[data-dsh-815]` 收全局；`.katex` / `.katex-display` 是 KaTeX 自带手写类名，必须 `:global()`，否则被 CSS Module 编译成「哈希_katex」
- 规格：新增 `specs/功能规格/正文公式溢出.md`，`specs/功能规格/README.md` 补清单
- `pnpm build` 通过，`pnpm test`（5 passed）

## 0.1.55 — 2026-12-04

修定时任务详情面板里文字与底色过近（用户第三次报同一处，截图箭头仍指「重复间隔」右侧步进器胶囊：白底、里面数字几乎看不见，并附言整块面板「文字颜色和背景色接近」）。这次该胶囊上是白底、也没有皮肤该加的铜金描边，说明上一轮的两条规则**整条未命中**。

- 根因既不是配色回退也不是 hash 漂移，而是**同一组件的两种挂载形态**。前两轮的 token 重绑挂在 A 级 `[data-testid='task-manager-page']`（TaskManagerPage 根节点）上，在任务管理页里实测有效；而详情视图（`ScheduleDetailView`，根节点 `aside[aria-label='任务详情']`）从对话右上的定时任务图标打开时会渲染到该根节点**之外**，`task-manager-page` 不再是它的祖先，重绑与内描边一起落空，token 退回宿主浅色值
- 用户截图逐像素采样证实：胶囊底 `rgb(245,246,247)`（= 宿主 `--dsw-alias-bg-module-platform` 浅色值 `#f5f6f7`），字仍是奶油 `#f4ead6`，实测 **1.10:1**；胶囊上也没有本文件加的铜金内描边
- 修法把两条规则的锚点扩成 `:is([data-testid='task-manager-page'], aside[aria-label='任务详情'])`。`aside` 的 `aria-label` 是宿主手写的语义属性（A 级，不参与构建 hash），详情面板自身即带；原 testid 保留，覆盖整页与手动创建表单。两个分支特异性同为 (0,3,0)，高于宿主自己的 `body:not([data-ds-dark-theme])`，不依赖样式表加载顺序
- 修后实测（1016x887 本机桌面客户端 GUI）：两种挂载形态下步进器均为 `#f4ead6` on `#24261c` = **12.85:1**，带 `inset 0 0 0 1px rgba(196,163,90,0.42)` 描边；规则页签与任务运行记录页签逐元素扫描 `<4.5:1` 元素均为 **0 项**。反向对照：对 `aside` 分支注入 `#f5f6f7` 后胶囊立刻退回 `rgb(245,246,247)`，移除即恢复，证明修复确由该分支承担
- 规格：`specs/项目规格/皮肤样式锚点.md` 失效史补记「『实测有效』只对当时那个挂载形态有效，容器锚点要选组件自身带的语义属性」；新增 `specs/功能规格/定时任务详情面板.md` 记录两种挂载的验收条件
- `pnpm build` 与 `pnpm test`（5 passed）通过，预演副本内 `pnpm install --frozen-lockfile` / build / test / `npm pack --dry-run` 全绿


## 0.1.54 — 2026-11-25

修对话正文里 ```diff 代码块的行文字与浅绿、浅红行底过近（用户报「修复一下这里面文字颜色和背景色过于接近的问题」，箭头指向助手消息里的 diff 围栏）。

- 根因不是配色选错，也不是锚点漂移，而是**覆盖的组件不对**：2026-09-24、2026-09-28 两轮修的 `FileDiff`（`ui-deliverables`，只出现在右栏「本轮改动」面板与改动卡片的悬停预览）行类名是 `_add` / `_del` 且带 `data-diff-line`；用户截图这块走的是另一条链路 —— `ChatView` 的 `conversation.chat.markdown.fence` slot 到 `DiffFenceLayer`（`dsh-client-ui-chat`）再到 primitives 的 `FenceCodeBlock({diff:true})`，行类名是 `_diffAdd_<hash>` / `_diffDel_<hash>`，**没有** `data-diff-line`，旧规则在这条链路上命中 0 个
- 于是出现「以前调过、现在又坏」：行底沿用宿主浅色主题的 `--dsw-alias-file-diff-added-bg #e6f4e7` / `deleted-bg #fce6e2`，而行内文字是皮肤为暗底那套 shiki 亮色（`CodeBlock` 用 css-variables 主题，每个 token 的内联 style 就是 `color: var(--shiki-token-*)`）。修前实测：正文继承 `label-primary #f4ead6` 落浅绿底 **1.05:1**、落浅红底 **1.00:1**；标点 `#ced4da` 1.31 / 1.25:1；字符串 `#69db7c` 1.54 / 1.46:1
- 修法沿用上一轮：只在浅色宿主、只在 diff 行本体上重设 shiki 变量（内联 `var()` 直接跟着变，不需要 `!important`），并把行文字压成墨色 `#1c1a14`；新增行 `+` 号压深到 `#0f6b2c`（5.84:1），删除行 `-` 号 `#ba2723` 落 `#fce6e2` 本来 5.16:1、不动
- 修后实测（本机桌面客户端 GUI，真实节点 `span.line._diffAdd_kjs70_177` / `._diffDel_kjs70_182`）：行文字 `rgb(28,26,20)` on `rgb(230,244,231)` = **15.29:1**、on `rgb(252,230,226)` = **14.54:1**；字符串 token `rgb(20,108,46)`；`+` 号 `rgb(15,107,44)`
- 锚点：D 级 `[class*='_diffAdd_']` / `[class*='_diffDel_']`（CSS Module localName 后缀，不随构建 hash 变），叠 A 级 `[data-chat-flow-kind]` 收到对话区、B 级 `body[data-dsh-815]` 收全局；深色主题整体排除
- 规格：`specs/项目规格/皮肤样式锚点.md` 失效史补记「同处报障先确认渲染链路是否为同一组件」
- `pnpm build` 与 `pnpm test`（5 passed）通过

# 更新日志

## 0.1.53 — 2026-11-24

修输入卡里「引入的文件」chip 悬停时文字与底色过近（用户报「引入进来的文件鼠标移入的展示上文字颜色和背景色过于接近」，箭头指向草稿里 `t3_tokio_basics.rs` 那颗 chip）。

- 根因是 hover 只换底不换字：宿主 `composer-editor.module.css` 的 `.reference:hover` 把底换成 `--dsw-alias-state-business-tertiary`（皮肤值 `#3a3828` 深橄榄），字仍取 `--dsw-alias-state-business-primary`，而该 token 在输入卡内为了宣纸浅底被压成暗铜 `#6b4e16`（`:246`）—— 本机实测 `rgb(107,78,22)` 落 `rgb(58,56,40)` 只有 **1.54:1**，hover 上去文件名整块沉进底里
- 修法按「深底只配奶油五级」：hover 态把字提到亮铜同族 `#e2c98a`，对 `#3a3828` 实测 **7.29:1**，与对话气泡里深底 `fileMention` 同值；未悬停时仍是纸底暗铜，保持 6.43:1 不动
- 关键做法：重绑 token 而不是直接写 `color`。chip 的 DOM 是外层 `[data-composer-chip]` 套内层 `span._reference`，内层自带 `color: var(--dsw-alias-state-business-primary)`，把 `color` 写在外层会被内层盖掉（实测外层已变、内层不变，hover 仍是暗铜）
- 锚点：宿主手写的 `data-composer-chip` / `data-composer-text-ref`（`ReferenceChipNode` / `TextRefNode` 的 `createDOM` 写入，A 级，不随 CSS Module hash 变）；图标走 `currentColor`，随字色一起变亮
- 实测（本机桌面客户端 GUI，造出真实 chip 后悬停）：修前 `rgb(107,78,22)` on `rgb(58,56,40)`；修后同一悬停态 `rgb(226,201,138)`，选择器命中 1 个；截图对比 `docs` 文件名由糊成一团变为清晰可读
- `pnpm build` 与 `pnpm test`（5 passed）通过
- 已知遗留（本次未动）：本文件 `:282` / `:286` 两条规则挂在 `data-input-backdrop` / `data-decoration` 上，当前宿主 bundle 里这两个属性 **0 命中**，即输入卡内斜杠命令 token 与引用 chip 的基础色覆盖早已失效，现由宿主默认 + 输入卡的墨色 token 兜底

## 0.1.52 — 2026-11-21

修「上下文已压缩」展开正文里的行内 code 与底同色（用户报「会话里面展开后的文字颜色 和 背景色过于接近」，箭头指向压缩摘要正文中的白色胶囊）。

- 根因与对话区、思考块、插件正文几处行内 code 同源：宿主 `.markdown :not(pre) > code` 只设近白底 `--dsw-alias-markdown-inline-code`（浅色主题 `#fafafa`，实测 `rgb(250,250,250)`）**不设字色**，字色继承皮肤全局奶油 `label-primary #f4ead6` —— 本机 1600×900 客户端 GUI 实测 **1.14:1**，整串胶囊白底白字
- 修法沿用皮肤行内 code 的「宣纸底 + 墨字 + 铜边」（`--vj-paper` / `#1c1a14` / `rgba(196,163,90,.45)`），深浅两态一致；正文普通文字取 `label-tertiary` `#9e9780`，落合成底 `#080a06` 已达 6.81:1，不动
- 锚点：宿主手写的固定类名 `compactionBody` / `compactionRow`（C 级，MessageItem 的 CSS Module localName，不参与构建 hash），叠 B 级 `body[data-dsh-815]` 收窄；本文件是 CSS Module，必须写 `[class*='compactionBody']`，裸类名会被编译成 `哈希_compactionBody` 而命中 0
- 实测（本机 GUI，取真实压缩记录「已压缩 280 条历史记录（约 124672 tokens）」，展开后 195 处行内 code）：行内 code 由 **1.14:1** 提到 **14.52:1**，195 处全部达标，浅色与深色两态同值；正文内 236 个叶子元素中 `<4.5:1` 由全部行内 code 降为 **0 项**；折叠行文字 **6.81:1**（深色态 9.31:1），本就达标未动
- 规格：新增 `specs/功能规格/上下文压缩折叠块.md`，并在 `specs/功能规格/README.md` 清单登记

## 0.1.51 — 2026-11-20

修会话顶部「统计」页红底徽章的文字与底色同色（用户报「会话 顶部 统计 页中，红色 色块中有文字，文字颜色和背景色一致」，箭头指向「执行内容」列的红色「失败 N」徽章）。

- 根因不是配色选错，而是 token 被当字色用：宿主徽章写的是 `color: var(--dsw-alias-bg-base)`（反色字），皮肤为露出油画把 `--dsw-alias-bg-base` 定为 `transparent`，字逐字变透明，实测 `rgba(0,0,0,0)` 落 `rgb(236,19,19)`
- 修法：只在徽章自身补字色，**不动全局 `bg-base`**（对话列、输入座、右栏都靠它透明）；红底同时压深一档 `#ec1313` → `#e01818`，白字从卡在 AA 线上的 4.50:1 提到 4.87:1，对面板深底仍有 4.08:1 的可辨度。错误红属设计风格第八条允许保留的宿主语义色，不换成铜金
- 锚点：A 级 `[data-slot='conversation.view']` + B 级 `body[data-dsh-815]` 收窄，徽章用 D 级 localName 后缀 `[class*='_failPill']`（包前缀 `O9N_wq` 属构建期 hash，禁止作锚点）
- 实测（1600×900 本机客户端 GUI `:57363`，构建产物同步到 profile 安装副本后刷新页面）：面板内 434 个文字元素逐元素扫描，`<4.5:1` 从 **2 项**降到 **0 项**；徽章 `#ffffff` on `#e01818` = **4.87:1**（修前透明）
- 规格：新增 `specs/功能规格/统计面板.md`，并在 `specs/功能规格/README.md` 清单登记

修侧栏「会话数据诊断」表头文字与底色过近（用户报「修复侧边栏 会话数据诊断 窗口的文字颜色和背景色过于接近」，箭头指向表头行「序号 / 类型 / T/S / 时间 (UTC) / 数据」）。

- 根因又是「宿主浅色 token 配皮肤奶油字」：表头是 sticky 行，底取 `--dsw-alias-bg-module-platform`，皮肤没接管该 token，浅色宿主主题下是近白 `#f5f6f7`；字走皮肤全局 `--dsw-alias-label-primary` `#f4ead6`，本机 1600×900 客户端 GUI 实测 **1.10:1**，五个列头全糊在白条上，与深橄榄表格体断裂成一块白斑。这是提问卡、插件设置、自动化任务页之后的同一根因第五处
- 修法照旧走 token 重绑：在面板根 `section` 内把该 token 压成面板同色 `#24261c`，不改插件源码、不逐单元格改色。作用域限 `:not([data-ds-dark-theme])`（暗色主题下该 token 本身是深色）
- 锚点：A 级 `aria-label`（插件写在根 section 上的 `原始数据` / `对话分组`，两个展示形式各一个根）；不用 `[class*='_root']` 一类 D 级 localName，该包前缀 `-vOKNW` 属构建期 hash
- 实测（1600×900 本机客户端 GUI `:57363`，构建产物同步到 profile 安装副本后刷新页面）：两态逐元素扫描 `<4.5:1` 的文字从 **5 项**降到 **0 项**；五个表头 **12.85:1**（修前 1.10:1）；行正文、选中行、展开的「原始数据」详情抽屉维持原深底档不变
- 规格：新增 `specs/功能规格/会话数据诊断面板.md`，并在 `specs/功能规格/README.md` 清单登记
- 已知边界：容器锚点用了插件的中文 `aria-label`（插件走 i18n 目录替换文案），宿主切到其他语言时该条会失配；此时退回宿主原色（白条），不会变得更糟。展示形式下拉的 `<option>` 列表由系统原生渲染，不受皮肤控制
- `pnpm test`（5 passed）；`pnpm test` 默认并发在本机偶发 vitest worker 启动超时，用 `npx vitest run --no-file-parallelism` 可稳定通过

修插件页「添加插件」弹框底部提示条文字与底色过近（用户报提示条两段说明读不出，箭头指向弹框底部「请确认插件来源可信…」）。

- 根因：提示条 `<p role="note">` 的浅奶油底 `#fef5e7` 由组件写死，字却取宿主的 `--dsw-alias-label-secondary`。皮肤把该 token 换成米色 `#d4ccb0` 后，落在浅底上实测 **1.49:1**
- 修法按「token 优先」：只在提示条自身把 `label-secondary` 重绑为墨二级 `#4a4638`，浅底不动，与既有的提问卡、会话管理弹框同档取色；第二段未带样式的 `<span>` 一并继承。修后 **8.73:1**
- 锚点：`role="dialog"[aria-label='添加插件']` + `role="note"`，两者均为组件手写 ARIA 语义（A 级）；外层限定在这张弹框内，避免别的深底 `role='note'` 被误压墨。不用 `[class*='installSafety']`（CSS Module localName，措辞随版本改）
- 实测（本机 `:57363`）：弹框内 `<4.5:1` 的文字元素由 **2 类**降到 **0 项**
- 已知边界：相邻警示图标是插件写死的琥珀 `#f59e0b`（对浅底 1.99:1），属非文字元素未达 3:1，但换成铜金等于把「警示」画成品牌色，本轮不动

修特点卡片页与会话内提问卡 / 决策卡的文字对比度（用户报「特点卡片中的文字颜色和背景色过于接近」「会话结束后弹出的卡片的文字颜色」）。

- 根因：`dsh-deep-ptc-mode` 的 `.dpt-*` 自带一层独立 `--cc-*` 调色板，按**宿主浅色主题**取值（`--cc-surface` ← 静态中性 50 `#fafafa`、`--cc-ink` ← label-primary）。皮肤把 label-primary 重绑成奶油 `#f4ead6` 后，主按钮「底取 `--cc-ink`、字取 `--cc-surface`」变成奶油底配近白字，实测 **1.14:1**
- 修法：不改插件源码，在 `[class*='dpt-pv']`（特点卡片页根）与 `[class*='dpt-cc']`（会话内卡片族）上重绑 `--cc-surface` / `--cc-raised` / `--cc-line` 到插件自己暗色分支那一档，卡底与字色同时回到「深底 + 奶油字」；`--cc-ink-2` / `--cc-ink-3` 按奶油五级提到 label-secondary 一档
- 归档态（`data-archived`，会话结束后卡片即进此态）插件把卡底设成 `transparent`，奶油字直接压油画；显式补回半透明橄榄底，保留虚线描边的「已归档」语义，不用 opacity 继续压
- 顺带给特点卡片页根补一层玻璃底：原先完全透明，正文压在油画亮部（旗帜高光）时可到 `rgb(84,78,66)` 一级
- 锚点：插件手写类名 `dpt-pv` / `dpt-cc` / `dpt-tb`（C 级固定名，不参与构建 hash），叠 `body[data-dsh-815]` 收窄；禁止写裸类名 `.dpt-pv-link`（CSS Module 会编译成 `哈希_dpt-pv-link`，命中 0 个），一律 `[class*='...']`
- 实测（本机 1600×900 客户端 GUI `:57363`）：卡片正文与特点卡片主按钮均 **14.11:1**（修前 1.14:1）；两处扫描的低对比度项分别由 **6 / 1 项**降为 **0 项**
- 已知边界：规则依赖插件类名，插件若改 `.dpt-pv` / `.dpt-cc` 前缀需跟着改

任务卡条目操作按钮改为胶囊（用户报「美化一下这些按钮」，指向确认 / 改 / 完成 / 重开 / 设为长期要求 / 删 这排操作）。

- 根因：这排操作在插件里全是 `.dpt-pv-link` —— 纯文字、无底色、无边框、无内边距，靠 `gap: 10px` 排成一行，只在条目悬停或聚焦时出现，既没有点击区域，也很难一眼分出「删」这种危险操作
- 修法只改皮相、不动插件结构与行为：铜金细边 + 抬升底 + `padding: 0 7px` + `border-radius: 999px` 的小胶囊，hover 走铜金 0.14（皮肤四档透明度里的 hover 档）；危险项（插件下发的 `data-danger`）常态红边红字、hover 转红底；禁用态按皮肤惯例压半透明
- 锚点：`[class*='dpt-tb']` 收窄到任务卡子树，不用裸类名 `.dpt-pv-link` 去命中页面级同一类名
- 实测（本机客户端 GUI `:57363`）：按钮文字 `#c8c0a4` 对胶囊底 **8.88:1**，本次不降对比度，只补点击区域与层级

## 0.1.50 — 2026-11-16

修右栏全屏时左栏、对话列整片透上来与右栏内容叠压（用户报「这个全屏的效果极差」，并追问能否全屏时隐藏左侧）。

- 根因不在宿主的全屏实现，而在皮肤：宿主右栏全屏是 100vw 的绝对定位覆盖层（`dsh-client-ui-sidebar-right` 的 `SidebarRight.tsx:342-345` 写内联 `width: 100vw` 并标 `data-sidebar-right-panel='fullscreen'`），撑底容器写 `background: var(--dsw-alias-bg-base)`，而皮肤在 `vj815.module.css:22` 把该 token 定为 `transparent`（为了让油画透出）。全屏覆盖 100% 视口后，底下的左侧边栏、对话列、输入卡整片透上来，与右栏文件树等文字互相叠压。`push` 态只占视口右侧一列、那块区域本来没有内容可透，所以此前没暴露
- 修法两条：① 全屏时把底层两列设为 `opacity: 0` + `pointer-events: none`；② 在面板子树内局部重绑 `--dsw-alias-bg-base` 为 `var(--dsw-alias-bg-layer-2)` 并给自身实底。全局 token 保持 `transparent`，油画该透出的地方不受影响
- 锚点：A 级 `[data-rightbar-fullscreen]`（`AppFrame.tsx:302` 宿主手写）+ A 级 `[data-sidebar-right-panel='fullscreen']`（`SidebarRight.tsx:345`）；底层两列宿主没有 `data-*` 可用（实测只有 class），退到 D 级 `[class*='sidebarCol']` / `[class*='centerCol']`，因此必须叠 A 级容器并写成直接子代收窄；不引构建期 hash
- 两条走法经实测否决：不用 `display: none`——框架栅格是内联 `grid-template-columns`（全屏态实测 `280px 600px 720px`），移除列会让右栏定位参考系 `rightbarCol` 位移、全屏内容整体错位；不用 `visibility: hidden`——宿主侧栏内部有 `.sectionLabel` 一类节点显式声明 `visibility: visible`，会在子代把隐藏覆盖回来，实测 `sidebarCol` 已 `hidden` 时「工作区」几个字仍然显示
- 实测（1600×900 浏览器访问同一 GUI，注入构建产物中的同一段 CSS 验证；`sidebarCol` / `centerCol` 选择器各命中 1、`[data-sidebar-right-panel='fullscreen']` 命中 1）：全屏态 `opacity` 0/0、`pointer-events` none、面板撑底 `rgba(36,38,28,0.88)`；退出全屏后恢复到 1/1、auto，`elementFromPoint` 在左栏区域命中侧栏内元素，左栏完整可点击
- 规格：新增 `specs/功能规格/右栏全屏呈现.md`，并在 `specs/功能规格/README.md` 清单登记
- 已知边界：底层两列只能用 D 级 class 子串定位，宿主若改 `sidebarCol` / `centerCol` 的 localName，这两条会失配；只在 `body[data-dsh-815]` 下生效，卸载皮肤即整体撤回
- 干净副本预演：`pnpm install --frozen-lockfile`、`pnpm build`、`pnpm test`（5 passed）、`npm pack --dry-run`（8 个文件与 `files` 字段一致）全绿

## 0.1.49 — 2026-11-14

修 Deep PTC 会话「当前上下文中的 Skill」卡片文字与底色过近（用户报「修复这个会话下这些内容，它的文字颜色和背景颜色过于接近」，箭头指向卡片标题行与 Skill 行）。

- 根因两条，都来自插件 `dsh-deep-ptc-mode` 按**浅色宿主主题**拼色：① 卡底取 `--dpt-card-fill` → `--dsw-static-neutral-50`（#fafafa），字走皮肤奶油 `--dsw-alias-label-primary` #f4ead6，本机 1600×900 客户端 GUI 实测标题与 Skill 名 **1.14:1**；同卡副行、描述与页脚（label-tertiary #9e9780）**2.80:1**。② 插件开着「界面特效」时另有 `body[data-dpt-ui]` 的 token 覆盖带 `!important`，把 label-primary 压回 #101828，而按钮底 `--dsw-alias-button-floating-fill` 仍是皮肤深橄榄 #3a3c2c，「全部保留 / 全部关闭」实测 **1.88:1**。
- 修法走 token 重绑，锚点用插件手写类名 `dpt-skills` / `dpt-btn`（C 级固定名）叠 `body[data-dsh-815]`：卡底换皮肤玻璃 `rgba(36,38,28,.92)`，`--dpt-accent` 换铜金，label 三档与 border、button-floating 一并回到深底档，另补一条按钮底。特异度 (0,2,1) 高于插件 (0,1,0)，不依赖样式表加载顺序，不改插件源码。
- 实测（1600×900 本机客户端 GUI，构建产物同步到 profile 安装副本后刷新页面）：标题 / Skill 名 **13.21:1**（修前 1.14）、副行 **8.66:1**（修前 2.80）、描述行 **8.66:1**、卡片页脚 **8.66:1**、「全部保留 / 全部关闭」**9.63:1**（修前 1.88）、卡片图标 **6.81:1**。
- 同一会话整页扫描：低于 4.5:1 的文字只剩两条探针误报（输入卡为宣纸渐变底、`backgroundColor` 透明，脚本向上找到 body 深底；按渐变值重算为 7.88:1 / 6.55:1）。侧栏选中会话行标题 18.04:1、时长文字 6.54:1。
- 规格：新增 `specs/功能规格/Skill 上下文卡片.md`，并在 `specs/功能规格/README.md` 清单登记。
- 已知边界：插件若把 `!important` 那段扩到 `.dpt-card` 自身，本条仍需按新 token 再跟一次；暗色主题分支未单独复测。
- 干净副本预演：`pnpm install --frozen-lockfile`、`pnpm build`、`pnpm test`（5 passed）、`npm pack --dry-run`（8 个文件与 `files` 字段一致）全绿。

## 0.1.48 — 2026-11-11

修会话「轨迹」页里形态标签与参数 JSON 树文字贴底色（用户报「轨迹里面有些文字颜色和背景色过于接近」，箭头指向形态标签列与工具行）。

- 根因是宿主轨迹插件按**浅色主题**拼色：四个形态标签（工具 / 子工具 / 上下文 / 助手）的底取 `state-*-tertiary`（近白 `#fef5e7` / `#e6faed`），字取同色系 500/400 阶或与其混合，实测 工具 **2.58:1**、子工具 **1.04:1**、上下文 **2.03:1**、助手 **3.23:1**；时间线坐标轴取 `label-caption` `#7e7866` = **3.48:1**、表格箭头 **3.82:1**、工具结果错误文字 `state-error-primary` `#ec1313` = **3.75:1**
- 同一页还漏了一处：事件详情「参数」页签的 JSON 树语法色是浅色主题的深色值，property `#881391` **2.04:1**、string `#c41a16` **2.81:1**、punctuation `#202124` **1.05:1**，括号与键名基本看不见
- 修法走 token 重绑：在宿主手写的 A 级容器 `aria-label='轨迹时间线'`、`data-trajectory-scroll`、`aside[aria-label='事件详情']` 内把 `state-warn-label/tertiary`、`state-success-primary/tertiary`、`state-error-primary` 换成深底档，标签底改同色相深橄榄实色（避免半透明底在选中行的铜金 28% 底上被抬亮）；`label-caption` 提一档到 `#c8c0a4`。助手标签的紫由 brand 与 error-secondary 混出，单独用 `data-role-kind='message'` 直给色；JSON 树把 `--json-tree-*` 七个变量重绑为皮肤代码块的 shiki 配色（变量由插件设在树根节点自身，故规则挂 `[class*='_root_']` 并在 aside 内收窄，不引构建期 hash）
- 实测（1400×900 本机客户端 GUI，构建产物替换安装副本后刷新页面即生效、未重启客户端；含悬停行、选中行、展开的事件详情与「参数」页签）：逐元素扫描 `<4.5:1` 的文字从 **8 类**降到 **0 项**；工具 **7.88:1**（选中行同为 7.88:1）、子工具 **7.15:1**、上下文 **7.61:1**、助手 **8.91:1**、箭头 **9.27:1**（选中行 5.40:1）、坐标轴 **8.42:1**、错误文字 **7.60:1**、JSON 键名 **6.81:1** / 字符串 **9.65:1** / 标点 **11.27:1**
- 规格：新增 `specs/功能规格/轨迹视图.md`，并在 `specs/功能规格/README.md` 清单登记
- 已知边界：时间线容器锚点用了宿主中文 `aria-label='轨迹时间线'`，宿主改文案或多语言时该条会失配；表格那部分走 `data-trajectory-scroll` / `data-role-kind`，不受文案影响
- 干净副本预演：`pnpm install --frozen-lockfile`、`pnpm build`、`pnpm test`（5 passed）、`npm pack --dry-run`（8 个文件与 `files` 字段一致）全绿

## 0.1.47 — 2026-11-11

降低右下角展签的层级，并在宿主底栏 / 模态出现时整块退场（用户报「降低右下角文案的层级，会挡住其他页面内容」，箭头指向会话详情页右下角的画名与时间地点）。

- 根因不是单纯的层叠顺序：展签 `position: fixed; z-index: 0`，名义上位于 `#root`（`z-index: 1`）之下，但宿主把右侧抽屉 / 底部操作栏画在自身合成层上时，展签仍透在内容之上；实测把 `#root` 调到 `z-index: 2`、`100` 都无法让「放弃 / 保存修改」底栏盖住它，负 `z-index` 又会被 body 油画背景整个吃掉（完全不可见）
- 修法两层：一是视觉降级——去掉整块渐变底色板（`background: none`）、整体 `opacity: 0.6`、右缘竖线 2px → 1px `rgba(196,163,90,0.45)`、字号降一档（主行 12.5 → 11.5px、副行 10.5 → 9.5px，体宽 265 → 237px）；二是区域被占用时退场——`body[data-dsh-815]:has(footer)`、`:has([role='dialog'])` 时展签 `opacity: 0`
- 实测（1650×1007 本机客户端 GUI，装本地 link 版本、刷新页面即生效、未重启客户端）：欢迎页与聊天页无 `footer`，展签 `opacity 0.6`、`background-image none`、`border-right 1px rgba(196,163,90,0.45)`、标题 `11.5px`；自动化任务详情抽屉 `footer` 命中 2 个、展签 `opacity 0`，「放弃 / 保存修改」按钮完整可见（改前展签文字压住按钮文字）
- 锚点：B 级 `[data-skin-chrome='caption']` + A 级 `body[data-dsh-815]`；退场条件用 E 级 `footer` 标签与 D 级 `[role='dialog']`，外层都挂 A 级 body；不引构建期 hash
- 规格：改写 `specs/项目规格/皮肤设计风格.md` 第三节第 4 条、第七条展签约束、第八条第 5 条；新增 `specs/功能规格/右下角展签.md`
- 已知边界：宿主若改用 `div` 承载底部操作栏，展签仍会淡淡透出；浅色主题未单独复测
- 干净副本预演：`pnpm install --frozen-lockfile`、`pnpm build`、`pnpm test`（5 passed）、`npm pack --dry-run`（8 个文件与 `files` 字段一致）全绿

## 0.1.46 — 2026-11-09

修自动化任务页「重复间隔」步进器里的数字贴底色（用户报，箭头指向详情页「重复间隔」右侧的白色胶囊）。

- 根因是宿主 `.ruleIntervalStepper` 的底取 `--dsw-alias-bg-module-platform`，皮肤没接管这个 token，浅色宿主主题下是近白 `#f5f6f7`；框内数字走皮肤全局的奶油 `label-primary #f4ead6`，实测 **1.10:1**，数字与步进箭头一起糊在白底上，白斑本身也与深橄榄面板断裂（2026-11-05 提问卡那条同因）
- 修法走 token 重绑：在页根 `[data-testid='task-manager-page']`（A 级锚点）内把该 token 压成面板同色 `#24261c`，数字 **12.85:1**；胶囊另补一道铜金细边（该页面板半透明、油画透出，深橄榄胶囊在画面上边界不清）。控件用 D 级 localName 后缀 `_ruleIntervalStepper`，不引构建期 hash；作用域限 `:not([data-ds-dark-theme])`，暗色主题下该 token 本身是深色
- 同页顺带修同类问题：填充按钮（「新建」「选择创建方式」「保存修改」）的字取 `--dsw-alias-label-primary-foreground`（浅色主题为白），压在皮肤铜金底 `#c4a35a` 上实测 **2.40:1**；在页根把它重绑成墨 `#1a1c14`，三处 **7.16:1**。实测本页只有 primary 按钮用到该 token，ghost 按钮走 `label-primary` 不受影响
- 实测（1875×918 本机客户端 GUI，刷新页面即生效、未重启客户端）：详情页与手动创建表单（重复改成「每天」后）各命中 1 处；该页低于 4.5:1 的元素从 **4 项**（1 处数字 + 3 个填充按钮）降到 **0 项**；临时加 `data-ds-dark-theme` 模拟暗色主题时规则不生效（token 回到宿主 `#353638`）
- 干净副本预演：`pnpm install --frozen-lockfile`、`pnpm build`、`pnpm test`（5 passed）、`npm pack --dry-run`（8 个文件与 `files` 字段一致）全绿

## 0.1.45 — 2026-11-09

修桌面端（Electron）整页像盖了一层深色、油画看不清（用户报，更新插件与重启客户端后出现；web 端正常）。

- 根因是 2026-09-30 那条补丁失效后重新露出：`<html data-windows-titlebar>` 下宿主 AppFrame 容器用 `--dsw-specific-sidebar-fill` 铺满整个视口，皮肤把这个变量定义成 `rgba(14,16,12,.88)`，88% 深色压在 body 油画之上
- 旧规则锚在 `[class*="frame"][data-dsh-frame]`，本次 DSH 升级后 `data-dsh-frame` 已不存在：当前 `app.asar` 内该属性 **0 命中**（`data-wco`、`data-desktop` 同样 0 命中），规则命中 0 个元素，补丁整体落空
- 修法只恢复框架底，标题条与三列各自底色不动：`[data-windows-titlebar] body[data-dsh-815] [class*='frame']:has(> :is([class*='sidebarCol'], [class*='centerCol'])) { background: transparent; }`；特异度 (0,4,1) 高于宿主的 (0,2,0)，不依赖注入顺序，`:has()` 把范围收窄到 AppFrame 一个容器
- 锚点：A 级 `[data-windows-titlebar]` + B 级 `body[data-dsh-815]` + D 级 class 子串；宿主类名是 `AppFrame.module.css` 的 hash 前缀，不作锚点
- 实测（1600×900 浏览器访问同一 GUI，页面内模拟 `html[data-windows-titlebar]`）：修复前 frame 背景 `rgba(14,16,12,0.88)`、画面与报障截图一致，修复后 `rgba(0,0,0,0)`、选择器命中 1；截图全图均值 / 暗像素占比 **33.0 / 89.8% → 42.8 / 62.4%**（报障截图 29.4 / 92.3%）
- `specs/项目规格/皮肤样式锚点.md` 失效史补一条：宿主「看起来像语义属性」的 `data-*` 也可能被移除，改锚点前要回查当前 `app.asar`
- `pnpm build` 成功、`pnpm test` 5 passed；真实 Electron 窗口内的效果本次未复测（客户端未开调试端口），上述数值来自宿主 CSS 原文与页面内等价模拟

## 0.1.44 — 2026-11-06

修任务看板（`@linxin666/dsh-client-ui-task-board`）里执行结果徽章、列头计数等文字与底色过近（用户报，箭头指向看板卡片、列头与「新建任务」）。

- 根因是插件按宿主浅色主题拼色：`.cardResult` / `.executionBadge` 拿 `state-*-primary` 作字、`state-*-secondary` 作底（`board.module.css:469-496`、`1607-1631`、`1746-1759`、`2689-2715`），宿主两档是同一色相的 500/400 阶（success `#22c55e` / `#4ed17e`），落在皮肤深底上实测「最近成功」**1.17:1**、「最近失败」**1.37:1**、「进行中」**1.00:1**
- 同一屏还有三处：列头计数 `label-tertiary #9e9780` 落 14% 铜金底 **4.25:1**；详情状态徽章 `state-error-primary #ec1313` 压暗底 **3.41:1**；「新建任务 / 重新执行」的白字取 `label-primary-foreground`，压在皮肤铜金底 `#c4a35a` 上 **2.40:1**
- 修法走 token 重绑，不逐个改插件类名：在看板主视图 `[data-dsh-taskboard-board]`（`TaskBoard.tsx:328`）与弹框根 `[class*='modalBackdrop'] > [role='dialog' | 'alertdialog']`（`ConfirmDialog.tsx:25-26`）内把 `state-*-primary` 提亮（success `#4ade80` / warn `#fbbf24` / error `#ff8a8a`）、`state-*-secondary` 换成同色 15~16% 半透明底，label 三级各提一档到奶油五级的上一级，`--dsw-alias-label-primary-foreground` 压成墨 `#1a1c14`；重绑后红底变亮，白字的「删除」按钮单独压回深红 `#b91c1c`
- 实测（1600x900 本机客户端 GUI，刷新页面即生效、未重启客户端；徽章取截图像素采样，其余取计算样式）：最近成功 **4.93:1**、最近失败 **5.15:1**、进行中 **9.57:1**、列头计数 **6.63:1**、卡片元信息 **8.29:1**、详情状态徽章 **6.76:1**、新建任务 **7.16:1**、删除 **6.47:1**；看板与详情逐元素扫描低于 4.5:1 的元素从 **10 项**降到 **0 项**
- 锚点：插件手写的语义属性 `data-dsh-taskboard-board`、`role='dialog' | 'alertdialog'`（A 级），类名只用 localName 后缀收窄（D 级），不引构建期 hash
- `pnpm build` 成功、`pnpm test` 5 passed

## 0.1.43 — 2026-11-06

修插件二级页（左栏「插件」→ 任一插件）面包屑、包名与 README 行内 code 贴底色（用户报，箭头指向「‹ 插件」、标题下的包名与正文里的近白胶囊）。

- 面包屑 `.crumb` 与包名 `.detailName` 取 `--dsw-alias-label-tertiary`（皮肤值 `#9e9780`），落在透出的油画上：报障截图（1920×1032）取样字 `rgb(157,150,129)` / 底 `rgb(56,52,41)` = **4.21:1**，12~12.5px 小字低于 4.5:1；在 `[data-plugin-detail]` 内提到 secondary `#c8c0a4`，同底色 **6.87:1**，hover 仍由宿主提到 label-primary
- README 正文（ui-primitives 的 `DetailDocument`，根节点带 `data-detail-document`）行内 code：宿主 `_markdown_* :not(pre)>code` 只设底不设字色，浅色主题下底是近白 `#fafafa`，字继承皮肤奶油 `#f4ead6` = **1.14:1**，胶囊里的包名整行读不出来；改宣纸底 + 墨字 + 铜边（约 **14.7:1**），与对话区行内 code 同一视觉语言
- 标题 `.detailTitle` 取样 **9.83:1**，不动
- 锚点：`data-plugin-detail` / `data-detail-document` 是宿主组件手写的语义属性（A 级），类名只取 localName 后缀 `crumb` / `detailName`（D 级）并套 A 级容器收窄，不引构建期 hash
- 干净副本预演：`pnpm install --frozen-lockfile`、`pnpm build`、`pnpm test`（5 passed）、`pnpm pack --dry-run`（清单与 `files` 一致）全绿；对比度数值取自报障截图取样，本次未在运行中的 GUI 复测

## 0.1.42 — 2026-11-06

修 dsh-context「上下文洞察」（v0.81.2）在皮肤下整批文字贴底色：插件按 `body:not([data-ds-dark-theme])` 判浅色，把 canvas 与控件底换成近白，皮肤又把字色接管成奶油档。

- 全屏洞察页与右栏面板：本机实测页底 `rgb(241,243,245)`、标题 `rgb(200,192,164)` = **1.52:1**；把插件 `--lc-canvas` / `--lc-control-track` 改回皮肤深色玻璃与暗色分支同值的 `--dsw-alias-bg-layer-2`
- 插件设置表单：底取 `--dsw-alias-bg-module-platform`（皮肤未接管，浅色 #f5f6f7），字是奶油 #f4ead6 = **1.10:1**；设置子树内压成 `#24261c`，暗色主题下 `--dsw-alias-label-dimmed` 提到 `#9e9780`
- 逐项处理：Markdown 正文行内 code（改宣纸底 + 墨字 + 铜边）、分段控件选中态（白字压铜底 2.4:1 → 墨字）、语义 chip 与「文件活动 / 命令执行」选中 chip、编队视图强调色小字与事件点、Markdown 链接色，亮暗两套
- 锚点只用插件手写的 `lc-*` 类名与 `--lc-*` 变量（C 级稳定名）；本文件是 CSS Module，裸写 `.lc-xxx` 会被编译成 `哈希_lc-xxx`（实测命中 0），统一写 `[class*='lc-xxx']` 并叠 `body[data-dsh-815]` 收窄，不引构建期 hash
- `specs/项目规格/皮肤样式锚点.md` 补 C 级锚点的一条约束：CSS Module 下引用插件裸类名必须用属性选择器或 `:global()`
- 仓库维护：`docs/` 下交接与审计记录不再入库，只保留预览图；`docs/preview.png`（1.84 MB）换成 `docs/preview.webp`（1920×1032，q90，84 KB），README 引用与 `.gitignore` 白名单同步
- `pnpm build` 成功、`pnpm test` 5 passed；文中对比度数值取自 2026-11-05 的审计实测记录，本次发布未在真实 GUI 里复测

## 0.1.41 — 2026-10-29

修设置 ›「Web 扩展」›「远程访问」页分段单选（继承 / 开 / 关）选中态与控件底同色（用户报，箭头指向「自动公网隧道」的「开」）。

- 选中块不由 button 自己画，而是组件的 `group::before`（`data-pill` 变体，位置走内联 `--segment-pill-*`）；插件给的底是 `background: var(--dsw-alias-bg-overlay, …)`，皮肤把该 token 定成 `#323428`（rgb 50,52,40）
- 控件底是 `color-mix(in srgb, var(--dsw-alias-label-primary) 7%, transparent)` 叠弹框底 `#24261c`，桌面端 `:56195` 实测合成 `#333429`（rgb 51,52,41）—— 与选中块对比 **1.00:1**，选中的「开」与控件底完全同色
- 修法：选中块改皮肤自己的选中档半透明铜金 35%（`rgba(196,163,90,.35)`）+ 1px 铜边（`inset 0 0 0 1px rgba(196,163,90,.6)`）；修后选中块对控件底 **1.63:1**、选中块上的奶油文字 **6.51:1**，铜边补一条清晰边界
- 同一页六处同类控件一起生效：总开关、裸 /api 要求配对、自动公网隧道、Cloudflare 配置同步、固定域名中继、局域网访问
- 锚点用 `role='group'` + `data-pill` 与设置弹框的 `data-shortcut-modal='settings'`（不引构建期 hash）；该组件在全家桶各插件里各有一份同构 CSS，只在设置弹框这六处实测过，其它页面不扩面；暗色主题下宿主本用 `rgba(255,255,255,.14)` 白块，整体排除
- `pnpm build` 成功、`pnpm test` 5 passed；桌面端真实 bundle 覆盖后刷新页面实测（修前 / 修后同状态对照，仅开关本条规则）

## 0.1.40 — 2026-10-27

- 提高记忆系统、可组合记忆详情及 9 个组件子页的说明、元数据、关系标签与参数提示亮度；补齐徽章与选择器的深橄榄背景。
- 浏览器临时注入编译结果实测：9 个组件子页的“随附”徽章对比度为 9.54:1，6 个选择器为 12.85:1；技能管理与分层策略的复杂参数已展开检查。未启用 Provider 的禁用表单未验证。
- 会话工具的退出码 neutral 徽章使用墨色文字，保留底色与状态圆点。
- README 安装与升级示例改为 desktop profile，并标注历史源码启动链路。

## 0.1.39 — 2026-10-19

修插件二级页（左栏「插件」→ 任一插件）里「来源信息」的代码来源值、以及标题旁的版本徽章文字贴底色（用户报，箭头指向代码来源那一条近白横条）。成因是宿主给这两处同一个底 token，皮肤只换字没换底。

- 宿主规则（本机客户端 asar 内 ui 包）：`.fO69Vq_facts code{…background:var(--dsw-alias-bg-module-platform);…}`、`._tag_brmue_4[data-tone="neutral"]{…background:var(--dsw-alias-bg-module-platform);color:var(--dsw-alias-label-secondary);…}`；皮肤没覆盖 `--dsw-alias-bg-module-platform`，浅色主题下它仍是 `#f5f6f7`，字却跟着皮肤换成奶油 `#f4ead6` / 米色 `#c8c0a4`
- 本机客户端 `:53801` 实测（dsh-fallback-guard / mneme 记忆库 / @linxin666/dsh-web-all 三个详情页数值一致）：代码来源 **1.10:1**、版本徽章 **1.68:1**
- 修法（`src/client/vj815.module.css`，「插件二级页」段）：两处并进对话区行内 code 的宣纸底 + 墨字 + 铜边；边界用 `inset box-shadow` 而非 `border`，值行高度 18px、徽章 45×19 与修前一致
- 锚点用宿主手写的语义属性 `[data-plugin-detail]` / `[data-plugin-source]`，类名只留 localName 后缀 `[class*='versionTag']`，不引用构建期 hash（`fO69Vq` / `brmue`）；作用域限 `:not([data-ds-dark-theme])`
- 修后实测（刷新载入新 bundle 后同一节点）：两处均墨字 `#1c1a14` 落宣纸 `#f3ead4` = **14.52:1**
- 受控对照：给 `body` 临时加 `data-ds-dark-theme`，本条规则不再命中，回落宿主的 `#353638` 深底 + `#f9fafb` / `#cfd3d6` 浅字（按 WCAG 公式约 11.5:1 / 8.6:1）—— 暗色主题下的真实渲染本轮**未实测**，只验证了作用域
- `pnpm build` 成功、`pnpm test` 5 passed；`lib\*` 覆盖 desktop / web 两个 profile 后刷新页面验证，三处 `client.js` sha256 一致
- 同页「卸载」按钮红字 `#ec1313` 落 `#080a06` 实测 4.42:1，用户未报、本轮未改

## 0.1.38 — 2026-10-11

修会话里斜杠命令（`/goal` 这类）的输入回显气泡整块糊住（用户报，截图里文字与底色几乎同色）。根因是**这类气泡与普通用户气泡不是同一个组件**，皮肤原有的深底规则对它命中 0 个。

- 气泡 DOM：命令气泡是 `-ja1rG_row / -ja1rG_stack / -ja1rG_bubble`，祖先链上没有 `userRow`；皮肤那条 `body[data-dsh-815] [class*='userRow'] [class*='bubble']`（`src/client/vj815.module.css:473`）因此整条落空
- 落空的后果：底走宿主的 `--dsw-specific-bubble`（浅色主题 = `var(--dsw-static-deepseek-50)`，本机客户端 asar 内该模块 CSS 原文：`.ja1rG_bubble{…;background:var(--dsw-specific-bubble);…;color:var(--dsw-alias-label-primary);…}`），字仍是皮肤全局的奶油 `#f4ead6` —— 本机 `:19387` 真实节点实测正文 **1.07:1**、`/goal` chip（铜金 `#c4a35a`）**2.16:1**
- 修法：锚点用宿主手写的语义属性 `data-chat-flow-kind='command-input'`（不随 CSS Module hash 变），把两种气泡并进同一条规则 —— 同深橄榄底 `rgba(52,48,32,.92)`、同铜边、同奶油字；类名仍只用 localName 后缀 `[class*='bubble']`，不含任何 hash 整串
- 修后实测（同一节点，刷新页面载入新 bundle 后）：正文 **11.06:1**、chip **5.49:1**；另有受控探针（先量原节点、再注入本条等价规则）得到同一组数值，修前 1.07 / 2.16
- `pnpm test` 5 passed（`tests/apply.spec.ts`）
- 同一 token 的第三处使用点 `-v1fjQa_bubble`（问答卡，文字同样取 `label-primary` / `label-secondary`）**本轮未改**：它当时没有出现在任何会话里，且除构建期 hash `v1fjQa` 外没有可用的稳定锚点，等它实际出现时再取证处理
- 未实测项：暗色主题下的命令气泡（宿主该 token 在暗色下本是 `var(--dsw-static-neutral-bluish-850)` 深色，按同值推算不劣化，未取实测值）

## 0.1.37 — 2026-10-01

修桌面端（Electron）整屏比 web 端偏暗（用户报）：同一套皮肤，桌面端 Mean 30.2、web 端 40.2。根因不是渲染器 / GPU 合成 / 色彩管理差异，而是桌面端布局插件在 **Windows 标题栏模式**下把皮肤的侧栏填充变量当成了整个框架容器的底色。

- 插件规则（`@deepseek-ai/dsh-client-ui-layout`，Windows 标题栏模式）：`[data-windows-titlebar] .BynINW_frame { background: var(--dsw-specific-sidebar-fill); … }`；该变量由皮肤定义成 `rgba(14, 16, 12, 0.88)`（`src/client/vj815.module.css:102`，语义本应是「侧栏填充」）
- 命中元素是铺满视口的顶层容器（`.BynINW_frame`，属性 `data-dsh-frame`，实测 1920×1032），于是 88% 不透明的深色盖在 `body` 的油画背景之上；web 端没有 `data-windows-titlebar`，同一容器走 `--dsw-alias-bg-base`（皮肤设为 transparent），因此不受影响
- 修法（`src/client/index.ts:189`，`appendRule` 段）：给 Windows 标题栏模式的框架容器覆盖背景，只动框架本体，`::before`（40px 标题条）与三列各自底色不动

  ```css
  [data-windows-titlebar] body[data-dsh-815] [class*="frame"][data-dsh-frame] { background: transparent; }
  ```

- 交接文档给出的原文是 `body[data-dsh-815] [data-windows-titlebar] [class*="frame"][data-dsh-frame]`，本机实测 `document.querySelectorAll` 命中 **0** 个：`data-windows-titlebar` 挂在 `<html>` 上，写成 `body[data-dsh-815]` 的后代在结构上永不成立；把这两段交换顺序后命中 **1** 个（同一元素）。选择器仍以 `[class*="frame"][data-dsh-frame]` 收窄，不用宽泛的 `[class*="frame"]`
- 本机桌面端实测（1920×1032 / dpr=1 / 首页状态，`lib\*` 覆盖到 profile 后的本机验证态）：修前 **30.2 / 91.5% / 24.4** → 修后 **40.1 / 64.0% / 31.5**（整体 Mean / 暗像素占比 / 右侧纯背景区 x1500-1900 y200-700），与 web 端对齐
- 受控对照（在同一页面把框架底改回 `var(--dsw-specific-sidebar-fill)` 再截图）逐区对比修后：侧栏 x0-280 逐点相同（平均绝对差 0.01，逐点相同占比 100%）、输入框填充色两态同为 `rgb(238, 228, 202)`、标题条中心 (960,20) 修后 `(14,16,13)` vs 修前 `(13,16,12)`（最大差 3.2/255，来自修前框架底在 `::before` 标题条之下多叠了一层 88% 深色）；油画可见区按预期变亮（主内容区平均绝对差 16.62）
- web 端回归（`http://127.0.0.1:3080/`，同视口）：**40.2 / 63.1% / 31.7**，与修前 40.1 / 63.0% / 31.7 一致；页面样式表里已确认加载的是本条新规则，且 `[data-windows-titlebar]` 在 web 端不存在、该规则命中 0 个元素
- `pnpm test` 5 passed（`tests/apply.spec.ts`）

## 0.1.36 — 2026-09-30

修侧栏 mneme「记忆」按钮右上角冲突计数徽章的文字与底色过近（用户报），按用户要求把底色换成更鲜艳的红、文字换成高对比色。成因是插件用两个宿主 token 拼配色，而皮肤改写了其中一个。

- 插件自绘便携样式（`@modusensus/dsh-mneme/lib/client.js:1416`）：`.mneme-entrybadge{…;background:var(--dsw-alias-state-error,#c33);color:var(--dsw-alias-bg-layer-1,#fff);…}` —— 底走宿主 `state-error`，字走皮肤已改写的 `--dsw-alias-bg-layer-1`（深橄榄 `rgba(28, 30, 22, 0.78)`，`vj815.module.css:23`），深橄榄字压在暗红底上
- 本机 `:3080` 实测修前：底 `rgb(204, 51, 51)`（`#cc3333`）、字合成 `rgb(67, 35, 28)`，对比度 **2.73:1**（10.5px / 600 的小字）
- 修法：皮肤在徽章自身把这两条钉死 —— 底 `#dc2626`（比 `#cc3333` 更饱和、更亮）、字 `#ffffff`；插件在同一元素上的 2px 外环（`box-shadow` 取 `bg-layer-1`，深橄榄）保持不动，仍把徽章从按钮底上托开
- 修后实测：底 `rgb(220, 38, 38)`、字 `rgb(255, 255, 255)` = **4.83:1**；几何未变（`x244 y118 w24 h16`，与 0.1.34 实测一致），两位数完整显示
- `pnpm test` 5 passed（`tests/apply.spec.ts`）

## 0.1.35 — 2026-09-30

修设置弹框左侧 tab 的选中态（用户报）：选中的那一项底为近白、字为奶油，几乎读不出来。根因是皮肤给这两个 token 定的锚点已不在弹框的祖先链上，不是配色取值问题。

- 宿主消费点：`ui-settings-general/src/client/SettingsRoot.module.css:163` 的 `.navCell.active` 取 `--dsw-specific-sidebar-nav-item-active`（hover 走 `:159` 的 `--dsw-specific-sidebar-nav-item-hover`），文字取 `--dsw-alias-label-primary`（皮肤值 `#f4ead6` 奶油）
- 皮肤旧锚点 `body[data-dsh-815] [data-slot='sidebar.settings'] [role='dialog'][aria-modal='true']` 在本机 `:3080` 实测命中 **0** 个 —— 弹框由 `SettingsRoot.tsx:67` 的 `createPortal(..., document.body)` 挂到 body 下，而 `[data-slot='sidebar.settings']` 只是侧栏底部的设置按钮行（全页该 slot 存在 1 个，但不在弹框祖先链上），token 因此一直回落到宿主的浅色主题值 `#ebeef2`
- 修法：锚点改为弹框自身的语义属性 `[role='dialog'][aria-modal='true'][data-shortcut-modal='settings']`（`data-shortcut-modal` 由 `SettingsRoot.tsx:70` 写死），不引用 CSS Module 的构建期 hash 前缀，宿主升级换 hash 也不会再失配；实测新锚点命中 1 个、旧锚点 0 个
- 修前实测（同一 active 节点，把 token 临时换回宿主浅色值做受控对照）：底 `rgb(235,238,242)` + 字 `rgb(244,234,214)` = **1.03:1**；修后底 `rgba(196,163,90,.32)` 合成 `rgb(87,78,48)` = **6.93:1**（hover token 口径合成 `rgb(58,56,37)` = 9.97:1；临时挂 `data-ds-dark-theme` 复测同为 6.93:1）
- `pnpm test` 5 passed（`tests/apply.spec.ts`）
- 同弹框内另有一处低对比**未改**：各模型卡的「删除」按钮 `#ec1313` on `rgb(36,38,28)` = 3.41:1（宿主写死的红色），本轮未动

## 0.1.34 — 2026-09-29

修侧栏 mneme「记忆」按钮两处（用户报）：图标与文案贴在一起没有间隔、右上角冲突计数的两位数字被裁掉一半。两条都来自插件自绘 DOM 与宿主类名拼接后的样式缺口，皮肤按值钉死，不改插件源码。

- 间隔：插件只给 `.mneme-topentry-native` 一句 `display:flex`（`@modusensus/dsh-mneme/lib/client.js:1315` 的 `.mneme-topentry{display:flex;flex-direction:column;position:relative}` 管的是外层容器），按钮自身没有 `gap`。本机 `:3080` 实测修前 `gap: 0px`，图标 `svg` 右边界与文案 `.mneme-topentry-label` 左边界同为 `133.5px`；同一行的宿主「新会话」按钮实测图标右 `123px` / 文案左 `129px`，即 **6px**。修法：皮肤给按钮补 `gap: 6px` 对齐宿主。修后实测图标右 `130.5px` / 文案左 `136.5px`，间隔 **6px**，内容组仍居中（中心 140px = 按钮中心）
- 徽章被裁：插件把冲突计数 `.mneme-entrybadge` 绝对定位成 `top:-3px; right:-3px`（`lib/client.js:1399`，`min-width:16px`，两位数即 24px 宽），而该按钮借了宿主的 `.newSession` 类名，连带继承 `overflow: hidden`。徽章越出按钮的部分因此被裁：修前实测按钮 `right 266 / top 120`，徽章 `right 268 / top 118`（rect `x244 y118 w24 h16`），右 2px 与上 2px 落进裁剪区，两位数只显示左半
- 修法：皮肤把该按钮的 `overflow` 放成 `visible`，徽章按插件原设计凸在角上完整显示。按钮内只有图标、文案与徽章，没有宿主 `.newSession` 用来做宽度动画的 `newSessionLabelMask`，所以放成可见没有副作用；徽章最远到 `x=269`，仍在 280px 侧栏内
- 修后实测：徽章右缘区间（`x=266`，此前被裁的 2px）`document.elementFromPoint` 命中徽章本体；展开态徽章与上方「新会话」按钮不重叠（徽章顶 118 > 新会话底 108）
- 收起态一并实测：按钮 36×36（`x10-46`），徽章 `x24-48`，徽章右缘 48 < 侧栏宽 56（`.sidebarCol` 为 `overflow:hidden`），同样不被裁；此态下徽章会盖住图标右上角约三分之一，是 36px 图标位放 24px 徽章的结构性结果（插件原设计如此），本轮未改
- `pnpm test` 5 passed（`tests/apply.spec.ts`）；仓库与 profile 两侧 `lib/client.js` sha256 一致（`3C9A59D8…`，本机验证态，`dsh plugin update` 会盖回）

## 0.1.33 — 2026-09-29

修任务看板卡片「删除」确认框整层透明、与背后执行 Prompt 文字重叠看不清（用户报）。根因是**弹层兜底规则漏了 `role='alertdialog'`**，不是宿主回归。

- 宿主 `._7D6uKa_modal { background: var(--dsw-alias-bg-base); … }`（任务看板删除确认框，`role='alertdialog'`）；皮肤 `:22` 把 `--dsw-alias-bg-base` 设为 `transparent` 好露油画，于是整层透出背后的详情正文
- 皮肤弹层实色兜底规则 `body[data-dsh-815] :is([role='dialog'], [role='menu'], …)` 里没有 `alertdialog`，对本框命中 0 条；同一插件里「未保存改动」确认框（`dsh-taskboard-discard-dialog`）同样是 `alertdialog`，一并漏掉
- 修法：把 `[role='alertdialog']` 补进该 `:is` 列表，其余取值不变
- 修前实测（本机 `:3080`，`getComputedStyle`）：`_7D6uKa_modal` 的 `background-color` = `rgba(0, 0, 0, 0)`，与背后正文同层叠加
- 修后实测：`background-color` = `rgb(36, 38, 28)`（不透明深橄榄），框内文字对底色 WCAG 对比度（自算，sRGB 线性化）—— 标题「删除任务」12.85:1、正文「确定删除…」9.54:1、「取消」12.85:1、「删除」15.34:1
- `pnpm test` 5 passed（`tests/apply.spec.ts`）

## 0.1.32 — 2026-09-29

接 0.1.31 的横向审计，修同批新增 token 的其余漏配：运行中蓝色文字与共享文字扫光、两张宿主浅底卡。

- A1–A3 运行中（「深度求索中，用时 …」）与共享文字扫光：宿主新增 `--dsw-alias-label-deep-diving` / `--dsw-alias-label-deep-diving-shimmer` / `--dsw-alias-label-shimmer`（`ui-theme/src/styles/design-platform.css:215/216/224` 浅色 = `color-mix(deepseek-500 70%, blue-950)`、`color-mix(deepseek-500 30%, blue-950)`、30% 透明黑扫光；`:330/331/339` 深色 = `color-mix(deepseek-450 55%, bluish-400)`、`color-mix(blue-300 65%, deepseek-400)`、45% 透明白），消费处 `ui-chat/src/client/chat/ChatView.module.css:121-122`（`.running` 把 shimmer 重绑成 deep-diving-shimmer 并把文字色取 deep-diving）与 `ui-primitives/src/TextShimmer.module.css:38`
  - 修前实测（本机 `:3080`，真实运行中行）：文字 `color(srgb .205 .367 .730)` = `rgb(52,94,186)`，同一行截图底色主色 `rgb(22,19,12)` → 按 WCAG 相对亮度 **≈3.1:1**；扫光 `rgba(0,0,0,.3)` 落在深底上不可见
  - 修法：皮肤 token 块直接取宿主**深色主题那套值** —— `--dsw-alias-label-deep-diving: #7d9ade`、`--dsw-alias-label-deep-diving-shimmer: #8abcfe`、`--dsw-alias-label-shimmer: rgba(255,255,255,.45)`
  - 修后实测：文字 `rgb(125,154,222)`，同一行底 `rgb(22,19,12)` → **6.67:1**；扫光计算值 `rgba(255,255,255,0.45)`
- A4 `schedule_create` 工具卡（`ui-schedule/src/client/ScheduleCreateCard.module.css:7/19/20`）：卡底写死 `--card-fill: var(--dsw-static-neutral-50)`（近白静态色），深色改写只挂 `body[data-ds-dark-theme]`（`:24-27`），皮肤跑浅色宿主主题下不命中 → 近白卡底配皮肤奶油 `label-primary`
  - 修法：按卡上宿主手写属性 `data-tool='schedule_create'`（`ScheduleCreateCard.tsx:53`）把 `--card-fill` / `--card-hover` 换成皮肤深橄榄 `#24261c` / `#2c2e24`；皮肤规则特异性 `(0,2,1)` 高于宿主 `.card` 的 `(0,1,0)` 与 `:global(body[data-ds-dark-theme]) .card` 的 `(0,2,0)`
- A5 桌面端引导卡（`ui-settings-account/src/client/DesktopOnboarding.module.css` 卡底取 `--dsw-alias-onboarding-card-fill`）：浅色那档是 80% 近白，深色那档才换深灰（`ui-theme/src/styles/onboarding.css:7` 与 `:13`），皮肤下同样是近白卡底配奶油字
  - 修法：皮肤 token 块按自己的玻璃面板取值 —— `--dsw-alias-onboarding-card-fill: rgba(36,38,28,.88)`、`--dsw-alias-onboarding-secondary-fill: #2c2e24`、`--dsw-alias-onboarding-checkbox-border: rgba(196,163,90,.5)`
- `pnpm test` 5 passed；仓库与 profile 两侧 `lib/client.js` sha256 一致（`CE59070A…`）
- **本轮未实测**：A4 需要会话里存在 `schedule_create` 工具卡（本机侧栏当前只列得出本工作区的两条会话，没翻到带该卡的会话）；A5 需要进桌面端引导页（本机 `:3080` 的设置面板实测只有「通用设置 / 模型 / 内置插件 / Agent 预设 / 已归档会话 / Web 插件 / 宠物 / 创意工坊 / 打开配置文件」，没有账户页入口）。两条目前只有「宿主源码 + token 字面值 + 特异性对照」这一档证据，待真实页面出现时复核

## 0.1.31 — 2026-09-29

修 DSH 0.2.0-rc.1 下 composer 弹层变浅灰玻璃底（用户报的模型 / 推理等级 / 访问模式三个菜单），以及这些菜单里图标仍是暗色。两处都是**升级新增的 token 皮肤没覆盖**，与上一版皮肤改动无关。

- 现象：点开「模型 / 推理等级」或「访问模式」，弹层是一块浅灰面板，皮肤的奶油字压在上面几乎读不出来；文字修好后前置图标与 `›` 箭头仍是近黑
- 根因 ①（弹层变灰）：0.2.0-rc.1 新增 `MenuSurface` 组件（`packages/client/ui-primitives/src/MenuSurface.tsx`、`MenuSurface.module.css:21`），菜单材质改由它的 `.material` 子层绘制 —— `background: var(--dsw-menu-surface-fill)` + `backdrop-filter: var(--dsw-menu-backdrop-filter)`，`z-index:-1` 画在表面自身底色之上。浅色主题该 token 是 `rgba(248,249,250,.58)`（`ui-theme/src/styles/design-platform.css:269`），皮肤只覆盖过旧的 `--dsw-specific-menu`（材质在旧构建里就是这个 token：`git show 2d3fd3971a:packages/client/ui-theme/src/styles/design-platform.css` 只有 `--dsw-specific-menu: rgba(248,249,250,.58)`，`MenuSurface.*` 在旧构建里不存在）→ 浅色玻璃盖在弹层暗橄榄底上
- 根因 ②（图标仍是暗色）：同版新增 `--dsw-alias-menu-icon`（`design-platform.css:226` 浅色取 `--dsw-static-neutral-bluish-800` = rgb(53,54,56)，`:341` 深色取 `label-primary-dimmed`），`ui-primitives/src/Menu.module.css:175` 的 `.itemIcon` 由旧版的 `color: var(--dsw-alias-label-tertiary)`（`git show 2d3fd3971a:...Menu.module.css`）改挂到它；`ModelSelect.module.css:285` 的箭头、`ui-input-trigger/MenuView.module.css:95/184/273`、`ui-settings-account/AccountMenu.module.css:31` 同源
- 修法：`body[data-dsh-815]` 的 token 块补 `--dsw-menu-surface-fill: #2c2e24` + `--dsw-menu-backdrop-filter: none`（实色之下模糊不可见），弹层规则内再按弹层自身底色定 `--dsw-menu-surface-fill: #24261c`；同一 token 块补 `--dsw-alias-menu-icon: #f4ead6`（与菜单文字同色）
- 实测（本机 `:3080`，DSH `0.2.0-rc.1-7bb30cd-dirty`，计算样式合成 + 截图像素复核）：材质层 `rgba(248,249,250,.58)` on `rgb(36,38,28)` → 合成 `rgb(159,160,157)`、行文字 `#f4ead6` **2.2:1**；修后材质层 `rgb(36,38,28)`、`backdrop-filter: none`，模型菜单两行 **12.85:1**（值列 5.25:1），推理等级四项均 **12.85:1**，模型列表 21 行最低 **5.25:1**（分组标题），斜杠菜单最低 **4.72:1**
- 图标实测：`span[class*='_itemIcon_']` 及其 `svg/path` 由 `rgb(53,54,56)` 变 `rgb(244,234,214)` = **12.85:1**，与文字同色；模型菜单两个 `›` 箭头同为 12.85:1；截图像素复核面板主体 `36,38,28`（修前同区域 `159,161,155`）
- `pnpm test` 5 passed；仓库与 profile 两侧 `lib/client.js` sha256 一致（本机验证态，`dsh plugin update` 会盖回）
- 同轮横向排查（只读取证，**本轮未修**）：升级新增且皮肤未覆盖、另会造成低对比的还有 —— `--dsw-alias-label-deep-diving` / `--dsw-alias-label-deep-diving-shimmer` / `--dsw-alias-label-shimmer`（`design-platform.css:215/216/224`；消费 `ChatView.module.css:121/122`、`TextShimmer.module.css:38`）。本机 `:3080` 正在运行的会话行实测：文字 `color(srgb .205 .367 .730)` = `rgb(52,94,186)`，截图像素主色 `rgb(22,19,12)` / `rgb(35,35,29)`，按 WCAG 相对亮度算 ≈ **3.1:1 / 2.6:1**；shimmer 扫光色为 `rgba(0,0,0,.3)`，落在深底上等于不可见。反向同类两条：`ui-schedule` 新建日程卡（`ScheduleCreateCard.module.css:7/19/20`，近白卡底）与 onboarding 卡（`DesktopOnboarding.module.css:7/156/159`）配皮肤奶油字。明细与逐条证据见 `docs/审计-2026-09-29-DSH-0.2.0-未覆盖token.md`
- 未验证项：上述横向排查的 5 条只有前三条在本机复现到真实节点（运行中行），两条反向条目仅有源码与 token 字面值证据，未在浏览器实测

## 0.1.30 — 2026-09-28

修 diff 视图在 DSH 0.2.0-rc.1 下重新出现的低对比（右栏「本轮改动」面板 + 改动卡片悬停弹框）——上一版修复挂的是 CSS Module 构建期 hash 前缀，升级后整体失配。

- 现象：改动卡片（「已编辑 xxx.md」）悬停弹出的预览卡、右栏「本轮改动」面板里，新增行是一片浅绿底 + 浅奶油字，几乎读不出来
- 根因：2026-09-24 那轮把规则挂在 `[class*='DoHURa_add']` 等 **hash 前缀**上；DSH 升到 `0.2.0-rc.1-7bb30cd` 后同一 CSS Module（`FileDiff.module.css`）的前缀变成 `N9Zj0W_`，六条选择器在本机 `:3080` 逐条实测命中 `0` 个，修复整体失效。**与 `dsh-better-sidebar` 被禁用无关** —— 该组件属宿主 `ui-deliverables`，不由那个插件提供
- 修法：按用户要求**只用固定类名**匹配，不含任何哈希整串。锚点取两样、各自独立可用：① 固定类名后缀 `[class*='_add']` / `[class*='_del']`（CSS Module 只在 localName 前拼构建期哈希，后缀由源码写定、不变），并加 `:not([class*='_added'])` / `:not([class*='_deleted'])` 挡开改动卡片的计数 span，外层再用容器钩子 `:is([data-changes-review], [data-changes-hover-preview])` 收窄作用域；② 宿主手写属性 `[data-diff-line='add'|'del']`（`ui-deliverables/src/client/FileDiff.tsx`）作为并列锚点。行号与 `+/-` 号不单独选择，而是在该行重设 `--diff-marker`（宿主 `.add .number / .add .sign` 取 `var(--diff-marker)`，本条特异性更高）；shiki 走 css-variables 主题（span 内联 `color:var(--shiki-token-*)`），故只需在行上重设 `--shiki-*`，无需 `!important`
- 实测（本机 `:3080`，同构探针 + 真实注入 CSS + 真实宿主类名，合成背景 + opacity 累乘）：新增行正文 **1.05:1 → 15.29:1**；shiki 字符串 **1.54 → 5.74:1**；shiki 标点 **1.31 → 8.3:1**；行号 **3.06 → 6.05:1**；`+` 号 **2.96 → 5.84:1**。暗底一侧未被误伤：hunk 头 / 弹框路径 / note 6.04:1、context 行 9.68:1
- 选择器自检（同一页探针，四组）：**类名后缀路径**（容器属性在、行只给固定类名）15.29 / 6.05 / 5.84 / 5.74 全达标；**属性路径**（本轮之前规则只挂 `data-diff-line` 时的实测）同为 15.29 / 6.05 / 5.84 / 5.74；**作用域对照**（同样的类名但不在两个容器内）保持修前的 `#f4ead6` on `#e6f4e7` = 1.05:1，说明收窄生效、不误伤别处；**近邻反例**（`z90sEq_added`）未被压墨（仍 `#22c55e`）
- 源码自检：`grep -n "\[class[*^$]?=['\"][A-Za-z0-9]{4,8}_"` 在该 CSS 里只命中注释里那句「禁止哈希整串」的说明，已无任何哈希整串选择器
- 未实测：删除行的浅红底（宿主 `#fce6e2`；其上 marker `#ba2723` 本身 5.39:1 达标故不动）沿用同一结构；**真实节点复测**待有 diff 卡片的会话（本次手头会话均无可复现卡片，本会话的改动卡片要等回合结束才渲染）
- 同页顺带实测、本轮**未改**：右栏 markdown 文档预览（`data-document-markdown`）在浅色与暗色两种方案下各扫 255 个文本叶子，**低于 4.5:1 的为 0**（最差 6.24:1 / 8.06:1）

修「选中态填充」这一族 token 漏配导致的低对比（用户报的团队成员筛选胶囊「全部」）。

- 现象：dsh-better-sidebar 团队任务板里 `lead` 左边的筛选胶囊是**空框**，鼠标移入才浮出「全部」两字
- 根因：胶囊是宿主 `ui-primitives` 的 `Pill`，`.active` 取 `color: var(--dsw-alias-label-primary)` + `background: var(--dsw-alias-button-ghost-active-fill)`。上游只在浅色主题给这套 token 赋值（`design-platform.css` 浅色块 198-200 行：`ghost-active-fill` = bluish-100、`ghost-active-border` = bluish-500），皮肤此前没接管 → 底解析为近白 `#ebeef2`，而皮肤全局把 `label-primary` 换成奶油 `#f4ead6`，实测 **1.03:1**；`.interactive:hover` 的背景换成皮肤那档暗金 `interactive-bg-hover`，字才显形 —— 正是「移入才显示」
- 修法：在 `body[data-dsh-815]` 的 token 块补齐 `--dsw-alias-button-ghost-active-fill: rgba(196,163,90,.28)`（与皮肤既有 `--dsw-alias-interactive-bg-active` 同值）、`--dsw-alias-button-ghost-active-border: rgba(196,163,90,.7)`（与 `border-l3` 同档）
- 实测（本机 `:3080`，DSH `0.2.0-rc.1-7bb30cd-dirty`，真实 CSS 规则 + 真实 token 的受控探针）：修前 `color rgb(244,234,214)` on `bg rgb(235,238,242)` = **1.03:1**；修后背景 `rgba(196,163,90,.28)`，截图像素复核底 `72,64,38`、字 `244,234,214` = **8.63:1**。用户截图同区域独立采样：底 `233,236,242`、字 `242,232,214` ≈ 1.03:1，与计算样式闭环
- 同一 token 还有三个消费点一并受益（未逐个实测）：`ui-trajectory` 回合头、`ui-schedule` 的 `DatePicker/ClockPicker .selected`（字同为 label-primary）、`extensions/ui-cordis` 的 `CordisRunRow .message`（字是 label-tertiary `#9e9780`，按合成底算 2.54:1 → 3.41:1，仍偏低，本轮未动它的字色）
- 未验证项：报障面板本身当前**不可复现** —— `dsh-better-sidebar` 0.22.1 的 peer 兼容门禁在 DSH 0.2.0-rc.1 下拒绝装载，profile 已 `disabled: true`，页面 `[data-team-board]` 计数 0；本次验证走的是同构探针，不是原面板
- 同页顺带实测到、本轮**未改**：`--dsw-alias-fill-l2` 在 `body` 层仍为空（皮肤只在 `sm-priorityBadge` 作用域覆盖过），`ui-jobs` 的 `.rowLineLive` 与 `.kind` 仍取上游浅色值

## 0.1.29 — 2026-09-28

修 composer 上方那条「进行中的目标 …」（宿主 `ui-goal` 组件）的文字与图标对比度。

- 根因：宿主 `GoalBar.module.css` 的 `.bar::before` 底取 `var(--dsw-specific-menu)`，皮肤把它定成深橄榄 `#2c2e24`（本机实测该值不透明、computed `rgb(44,46,36)`；`backdrop-filter: blur(40px) saturate(1.5)` 不改变成色）。而皮肤里那条 `[data-goal-bar]` 规则是按**上一版「条底是主题浅色 `#f5f6f7`」**写的，把 label-primary / secondary / tertiary 一律压成墨色系 —— 墨字落深底，方向正好相反；它同时漏了目标正文走的 `--dsw-alias-label-primary-dimmed`（皮肤未定义 → 落到浅色主题近黑 `#151517`）
- 修前实测（`:3080` 真实节点，ds-harness 工作区会话「检查项目和插件有没有更新」；计算样式 + 合成背景 + opacity 累乘）：标签「进行中的目标」**1.26:1**、目标正文 **1.32:1**、目标图标与暂停 / 编辑 / 清除三个操作按钮 **1.83:1** —— 与用户截图里「整条糊进底色」一致
- 修法：条内改为深底提亮，与 todo 面板 / 排队坞同族，并补上 dimmed 档 —— `label-primary #f4ead6`、`label-primary-dimmed #d4ccb0`、`label-secondary #d4ccb0`、`label-tertiary #c8c0a4`、`label-caption #9e9780`；修后依次 **11.54:1 / 8.58:1 / 7.57:1**（三个操作按钮 opacity 1），编辑态输入框文字 11.54:1、hover 态按钮字 8.58:1
- 截图像素口径复核：条区域（rect `478,327,717,36`）底主色 `44,46,36`、前景亮色主色 `210,202,174`（≈`#d4ccb0`），与计算样式一致
- 暗色主题复核（宿主把条底换成 `rgba(48,49,54,.5)`，合成 `rgb(35,35,39)`）：标签 13.11:1 / 正文 9.74:1 / 图标 8.6:1，故该规则去掉 `:not([data-ds-dark-theme])` 未造成劣化
- `pnpm test` 5 passed；仓库与 profile 两侧 `lib/client.js` sha256 一致
- 明细见 `docs/交接-2026-09-24-低对比修复.md` 第九节

## 0.1.28 — 2026-09-24

修一处行内 code 胶囊内的文件引用对比度。根因是 0.1.26 起「气泡里的 fileMention 改用亮铜」那条规则越界命中了浅纸底的胶囊。

- `pkg/package.json` 这种「目录 + 文件名」写法里，后半截是宿主渲染的 `button[class*='fileMention']`（带 `</>` 图标，图标取 `currentColor`），而 0.1.26 给气泡内文件引用设的亮铜 `#e2c98a` 是按深橄榄底选的 —— 落进行内 code 的宣纸底 `#f3ead4` 只剩 **1.33:1**（计算样式 1.35:1）。用户截图里表现为文件名几乎与纸面融成一片，而前半截 `pkg/` 是普通 code 文本、走胶囊墨色，看着正常。新增规则把胶囊内的文件引用收窄到浅纸底那一档暗铜 `#6b4e16`，**6.43:1**（设计色 6.29:1），图标随 `currentColor` 一起变深
- 作用域靠 `:not(pre) > code` 限定，特异性 `(0,4,4)` > 原亮铜规则的 `(0,4,2)`，无需 `!important`；深底气泡上的文件引用仍走亮铜。独立复核用注入探针验证：markdown 内非 code 的 `fileMention` 仍 `rgb(226,201,138)` 且不匹配新选择器，`code` 内为 `rgb(107,78,22)`
- 复核：仓库 `lib/client.js` 与 profile 侧同名文件 sha256 一致；`pnpm test` 5 passed
- 未实测项：真实指针悬停（宿主 `:hover / :focus` 只加下划线、不改 color，已从规则层面核对）；非 code 场景的 `fileMention` 当前页面无实例，靠探针验证
- 同页顺带实测到、本轮**未改**：改动卡片 `-N` 计数（浅 header 4.31:1 / 深卡片 3.92:1）、工具调用行文字 4.51:1、加载态骨架 1.00:1，明细见 `docs/交接-2026-09-24-低对比修复.md`

## 0.1.27 — 2026-09-24

适配 DSH **0.1.7-rc.1**（本机 `:3080` 实测构建 `f867838-dirty`）。三处都是同一族根因：宿主换了底 / 换了 DOM 钩子，皮肤按旧假设压出来的层级反向。全部为注入式覆盖、不改插件源码。

- 思考块正文（`[data-variant='think'] [class*='thinkBody'] [class*='markdown']`，宿主走 `--dsw-alias-label-tertiary`）：正文直接浮在暗油画底上（合成背景实测 `#080a06`），**6.81:1**，比同页助手正文（`#f4ead6`，16.65:1）暗一整档 → 提到深底次要档 `#d4ccb0`，**12.37:1**；折叠态那一行预览（`_3kTACG_summaryText`）一并提亮
- 思考块内的行内 code：宿主给的是近白胶囊（浅色主题 `--dsw-alias-markdown-inline-code` = `#fafafa`），字色却跟着思考正文走，实测 **2.80:1**（比正文更糟）→ 并进既有的「宣纸底墨字」规则，**14.52:1**
- 「在本地打开」分裂按钮图标：新版把 `img` 的 src 从绝对路径 `/open-in-app/icon/...` 改成相对路径 `open-in-app/icon/explorer`，旧选择器 `[src*='/open-in-app/icon']`（带前导斜杠）命中 **0** 个元素，整段规则落空 —— 官方彩色 PNG 于是露出。改用宿主语义钩子 `div[data-open-target]:has(> button > img[class*='appIcon'])`（语义属性 + 类名子串 + 直系结构，都不随 CSS Module hash 变），换成 13×13 mask 线性文件夹、跟随 `currentColor`；**像素复核：图标区蓝像素 23 → 0**，同时出现奶油色 mask 描边。尺寸 / 圆角 / 内边距不再干预（宿主 compact 态自身 43×24、圆角 9px，边框与分裂分隔线已取皮肤的 `--dsw-alias-border-l4`）
- diff 视图（组件 `DoHURa_*`；两个容器：右栏「本轮改动」面板 `[data-changes-review='true']` 与对话区改动卡片上悬停弹出的预览卡 `_preview_178vx_*`，后者没有那个语义钩子，只挂钩子的规则会漏掉它）：新增行浅绿底 `#e6f4e7` 上是奶油字 **1.05:1**、shiki 亮色 token **1.31~1.54:1**、行号 `#01a241` **3.06:1**、表头 `-N` **4.42:1** → 浅底行压墨 + 行内换一套深色 shiki token（正文 15.3:1、字符串 5.74:1、关键字 6.3:1、注释 6.6:1、函数 6.8:1、常量 7.0:1、参数 6.0:1、标点 8.3:1）。规则不挂容器钩子、直接落在行类上，故**任何容器**里的该组件都被覆盖；复测两个容器**低于 4.5:1 的条目均为 0**（最低 5.74:1）
- `pnpm test` 5 passed
- 未实测项：删除侧 `[class*='DoHURa_del']` 的浅底值（手头 diff 为纯新增 `+27/-0`），规则按同一结构写了但值未实测

## 0.1.26 — 2026-09-24

适配 DSH 0.1.7-rc.1 的两类破坏性变化：一批原浅色面板改成深底、一批原深色面板写死近白，皮肤按旧假设压出的文字层级全部反向；另有一条 DOM 钩子改名，让「时间/用量常显」规则整条失效。

- 消息尾部时间与「用量 N tok」：宿主把悬停揭示容器换成新属性（`[data-time-hover-root]` 查询返回 null），原规则落空，`div[data-clock]` 实测 opacity 0、整块不可见（用户截图里那行「用量 1M tok 11:52」像素实测约 1.5:1，等于 `#9e9780` 以约 25% 不透明度叠在 `#23231d` 上）。改按 `[data-clock]` 常显；用户消息行的 opacity 由内联样式控制，需 `!important`。修后 6 个时间容器 opacity 全为 1，时间戳与用量标签 6.81:1
- 排队坞 `[data-queue-dock]`：坞面在新版变成透明（旧版取 `--dsw-specific-tip` 的浅色 `#f5f6f7`），坞内那条「压墨色」覆盖于是把墨字直接搁在暗油画上——标题「2 条排队消息」1.14:1、队列图标 2.64:1；展开后的条目正文还走 `--dsw-alias-label-primary-dimmed`（浅色主题下是近黑 `#151517`，1.09:1），每行右侧操作按钮被宿主设成 opacity .45（图标实际 2.21:1）。坞内恢复浅色层级、补上该 token、操作按钮改常显。标题 16.65:1、图标 6.81:1
- todo 面板 `[data-testid='todo-panel']`：面板底在新版是深橄榄 `#2c2e24`（旧版为主题浅色），皮肤压的墨色标题「任务」1.26:1。面板内恢复浅色：标题 11.54:1、条目 8.58:1、进度与图标 4.72:1
- 本轮改动卡片 `[data-changed-files='true']`：卡面是皮肤深橄榄，但宿主把 header 按钮的底写死成近白 `#fafafa`，而 header 文字取 label-primary（皮肤奶油 `#f4ead6`）——「已编辑 N 个文件」1.14:1、+N 计数 2.18:1。header 内压回墨色，标题 16.67:1、+N 改深绿 4.81:1
- present 文件卡 `[data-presented-file]` 的说明文字走 label-tertiary，白卡上 2.80:1 → 补齐墨色层级 7.23:1
- 对话气泡里的 fileMention：原 `#6b4e16` 暗铜是按浅纸底选的，气泡底实测 `#1c1e15` 深橄榄，2.19:1 → 改亮铜 `#e2c98a`，10.42:1
- 侧栏选中行（铜金高亮 `#897442`）：时长 1.03:1、行内操作图标 1.55:1 → 分别提到 `#f2e6c6` / `#fff8e8`（规则已加，未取得修后实测值）
- 全部为注入式覆盖、不改插件源码；`pnpm test` 5 passed

## 0.1.25 — 2026-09-23

两处第三方插件的浅底浅字，压成皮肤深底：产出「在文件夹中显示」按钮与会话优先级徽章。

- 产出按钮（dsh-better-sidebar 0.19.1 的 `css.producedMore`，即「本次产出」行右侧那一枚，单轮产出超过 6 个文件时才渲染）：插件只声明 font 与 label-tertiary，没重置按钮的 UA 外观，于是自带 buttonface 灰底与 2px outset 白边，皮肤米灰字 `#9e9780` 压上去只有 1.83:1（实测按钮底 `rgb(107,107,107)`）。覆盖：选择器末段限定 `button`（同类的「+N」计数是 span，不受影响）、`appearance: none` 清 UA 外观、底与边换成产出 chip 同族 token（`bg-layer-2` / `border-l2` / 圆角 999px）、字色提到奶油 `#e8dcc0`，并用 `text-decoration: none !important` 压掉插件写在内联 style 上的下划线
- 优先级徽章（dsh-session-manager 0.5.1 的 `.sm-priorityBadge`，即「标签/备注」按钮里的 P3）：插件走 `var(--dsw-alias-fill-l2, #eee)` 与 `var(--dsw-alias-label-secondary)`；815 皮肤没有定义 fill-l2，底落到回退值 `#eee`，字则是皮肤的米色 `#c8c0a4` —— 1.57:1（P1/P2 走插件写死的橙/黄，不受影响）。在徽章自身重设这两个 token 为橄榄深底加米字
- 两条都沿用既有做法：注入式覆盖、不改插件源码；必须用属性选择器，本表是 CSS Module，类选择器会被 hash 成 `.xxxx_sm-priorityBadge` 而失配
- 实测（1600x900，:3080 真实 GUI，刷新页面即生效、无需重启 `dsh web`）：按钮 `rgb(232,220,192)` 压 `rgba(36,38,28,.88)` 为 11.27:1、徽章 8.42:1
- 测试：`pnpm test` 5 passed

## 0.1.24 — 2026-09-19

侧栏底部三个插件的入口在收起态竖排，两态统一成纯白 16px 图标。

- 现象：侧栏收起（rail 56px 宽）后，左下角那排入口仍横排、整行溢出栏外，「会话管理」的文字被挤成竖排四行；性能监控（lag-trace-pro）图标比兄弟偏高 4px、会话管理（dsh-session-manager）图标颜色比兄弟淡一档
- 根因：宿主 `packages/client/ui-sidebar` 的 `SidebarRoot.module.css` 在收起态只给 `.footerActions` 加 `justify-content: center` + `width: auto`，`flex-direction` 仍为 `row`；三个插件入口横排总宽 `36+48+28=112px`，在 56px 宽的 rail 里居中后整体溢出（x=-28），`dsh-session-manager` 的按钮被压到 48px 宽，文字换行成四行把该行撑到 78px。偏高则是 `lag-trace-pro` 自带 28px 圆钮、与 36px 按钮顶对齐所致
- 覆盖：`src/client/vj815.module.css` 新增 73 行（注入式，不改插件源码）——收起态 `[class*='footerActions']` 改 `flex-direction: column`，四个入口统一 36x36、水平居中于 rail、间距 4px，`dsh-session-manager` 收起后只留图标（`aria-label` 保留）；两态通用前景统一 `#fff`（含 hover），图标尺寸由 18/14/18px 统一为 16px，容器统一 36px 高并垂直居中，`lag-trace-pro` 的 28px 圆钮拉成 36x36
- 坑：`lag-trace-pro` 的角标类名 `.ltp-btnBadge` 含 `ltp-btn` 子串，`[class*='ltp-btn']` 会连角标一起命中、把它拉成 36x36 红块盖住波形图标；该族 5 处选择器改用属性词匹配 `[class~='ltp-btn']`
- 实测（1600x900，真实 GUI；刷新页面即可生效，无需重启 `dsh web`）：收起态 `footerActions` 由 `[-28,762,112,78]` 变为 `[10,684,36,156]`、四入口 x=10 且均 36x36；展开态四图标中心同为 y=826、`color` 均 `rgb(255,255,255)`，`.ltp-btnBadge` 恢复 14x14 停在按钮右上（与图标重叠 2x2px）
- 测试：`pnpm test` 5 passed

## 0.1.23 — 2026-09-16

皮肤底图换成 WebP，发布包体积从 5.23 MB 压到 0.73 MB。

- `assets/` 新增两张 WebP（quality 80 / effort 6）：4K `3840x1351` 0.51 MB（原 JPEG 2.16 MB）、2K `2560x901` 0.20 MB（原 0.89 MB）；像素尺寸不变，JPEG 原图保留作源，可随时回退或换档
- `scripts/embed-art.mjs` 改读 `.webp` 并把内联 MIME 换成 `image/webp`；`tests/apply.spec.ts` 里硬编码的 `data:image/jpeg` 背景图断言同步更新
- 体积：`lib/client.js` 4.31 MB → 1.04 MB，发布包 8 个文件 5.23 MB → 0.73 MB（相对最初的 8.7 MB 已降到 8.4%）
- 兼容性：WebP 全局支持率 96.09%（caniuse）；Chrome 32+ / Firefox 65+ / Edge 18+ / Safari 16+ 完整支持（Safari 14.0–15.6 需 macOS 11 Big Sur 及以上），仅 IE 11 不支持
- 验证：WebP q80 与原图在铺满与 3x 放大下无可见差异；隔离 profile 起 `:3099` 实例，下发的 client bundle 内 `data:image/webp` 2 处、`data:image/jpeg` 0 处；`pnpm test` 5 passed

## 0.1.22 — 2026-09-16

发布链路改用 npm 可信发布（Trusted Publishing / OIDC），不再使用 NPM_TOKEN。

- 新增 `.github/workflows/publish.yml`：推纯版本号 tag（如 `0.1.22`）或手动 dispatch 触发；`id-token: write` 让 npm CLI 在 publish 时自动用 OIDC 换取短期凭据，发布步骤不注入任何 token
- 步骤为 `pnpm install --frozen-lockfile` → tag 与 package.json 版本一致性校验 → `pnpm build` → `pnpm test` → `npm publish --access public`；provenance 由 npm 在 OIDC 下自动生成，无需 `--provenance`
- 工具链固定 pnpm 12.4.1（与 lockfileVersion 9.0 配套）与 Node 24（npm CLI ≥ 11.5.1 才支持 OIDC），并按发布构建要求关闭依赖缓存
- `package.json` 补 `repository` 字段：npm 要求它与 GitHub 仓库一致，此前缺失会导致 provenance 生成失败
- 验证：干净副本复跑 install / build / test（5 passed）与 `npm pack --dry-run`（16 个文件）全绿；真实链路由 0.1.22 的 tag 触发首次运行

## 0.1.21 — 2026-09-16

`@linxin666/dsh-client-ui-task-board` 的侧栏「任务看板」按钮，改成与上方「新会话 / 记忆」两枚按钮同款。

- 侧栏「任务看板」入口（该插件注入的 `[data-dsh-taskboard-entry]`，即它 `board.module.css` 的 `.entry`）原本是 36px 高 / 8px 圆角 / 左对齐 / 13px 次要色文字的透明导航行 —— 与它上方宿主「新会话」按钮、mneme「记忆」按钮（38px 高 / 12px 圆角 / 铜边 / elevated 底 / 内容居中）并排时明显不是一套观感
- 按本文件里已有的 `[data-dsh-timeragent-entry]` 段同款写法，把该按钮覆盖成兄弟按钮的盒模型（38px 高 / 12px 圆角 / `0.5px` 铜边 / `--dsw-alias-button-elevated-fill` 底 / 内容居中 / 14px 500 文字），仍是不改插件源码的注入式覆盖
- hover 走 `--dsw-alias-button-floating-hover`；看板打开时插件在行上打的 `data-active` 高亮会被新底色盖掉，按同档补回（`--dsw-alias-interactive-bg-active` + `font-weight: 600`）
- 收起态对齐宿主 `.collapsed .newSession`：36x36 图标按钮、透明底、12px 圆角（插件自带的 50% 圆形在此收正）
- 实测展开态三枚按钮 252x38 / x=14 / 12px 圆角 / 1px 铜边 / `rgba(52,54,40,.9)` 底完全一致，收起态同为 36x36 / x=10；`pnpm test` 5 passed

## 0.1.20 — 2026-09-16

底部工作台终端（dsh-better-sidebar 的 xterm）白底浅字，压成皮肤暗底。

- 现象：头部工具条「展开底部面板」打开的终端底色纯白、文字奶油色，几乎看不见
- 根因：插件的 `xtermTheme()` 按 `isDarkScheme()` 选主题，surface 取 body 上的 `--dsw-alias-bg-base`，透明时回退 `dark ? #111114 : #ffffff`。皮肤为露油画把该 token 设成 `transparent`，宿主又是浅色方案（`html` 内联 `color-scheme: light`、body 无 `data-ds-dark-theme`），回退于是落到 `#ffffff`；而前景取皮肤的 `label-primary #f4ead6`（不透明，正常通过）—— 白底奶油字 1.10:1。ANSI 16 色同样按 light 档取了 one-light。白底不是加载错误，是该回退链的合规结果
- 修复在皮肤侧覆盖 xterm 渲染面，不动插件源码：`.xterm-viewport` 底 `#141610 !important` 压掉内联白底；16 组 `.xterm-fg-N` / `.xterm-bg-N` 换成与暗底匹配的 one-dark 系（0 号 `#5c6370`、8 号 `#7f8694` 提亮到可读档，15 号 `#ffffff`）；选区走铜金 `rgba(196,163,90,.32)`；光标块内文字压回墨色 `#1c1a14`（插件把它填成 `#ffffff`，白字落在奶油块上同样看不见）；`dim` 语义改用 `opacity .7` 保留
- 外部类名必须包 `:global()`：本文件是 CSS Modules，直接写 `.xterm-viewport` 会被哈希成 `.xxxx_xterm-viewport` 而匹配不到（首轮规则就是这么静默失效的）
- 作用域限 `:not([data-ds-dark-theme])`：暗色方案下插件本就用深底 + ANSI_DARK，避免反向回归
- 实测：viewport 计算背景 `rgb(20,22,16)`、默认文本 `rgb(244,234,214)`（15.2:1），ANSI 0–7 与光标块按新配色渲染；`pnpm test` 5 passed

## 0.1.19 — 2026-09-14

提问卡（ui-user-questions）的作答框字色与底色过近，压成深底。

- 提问卡是输入座的兄弟（`data-question-key`），不在输入卡内，拿不到输入卡那层墨色 token；卡内自由作答框（`.customBlock`）的底取宿主 `--dsw-alias-bg-module-platform`，皮肤没接管该 token，浅色主题下是近白 `#f5f6f7`，而框内文字是皮肤全局的奶油 `label-primary #f4ead6` —— 只有 1.10:1，输入值与占位符一起糊在白底上；输入框还成了块白斑，与深橄榄卡面断裂
- 在提问卡子树内把该 token 压成卡面同色 `#24261c`：输入值 12.85:1；占位符（`.fieldInput::placeholder`）原值 `label-caption` 对深底只有 3.48:1，另提一档到 `label-tertiary #9e9780`（5.25:1）
- 作用域限 `:not([data-ds-dark-theme])`（暗色主题下该 token 本身就是深色）；plan review 卡走 `data-plan-review-key`、底取 `--dsw-specific-input-major`，不受影响；卡外任何使用该 token 的表面实测仍是 `#f5f6f7`

## 0.1.18 — 2026-09-13

右栏 tab 图标与字色、排队坞、轮次导航轨、设置卡片边框与弹框文字的一批对比度修复。

- 右栏 tab 的文件类型图标原本是宿主下发的彩色实心方块（markdown 蓝、文件夹琥珀），改成皮肤那套线性描边：新画一枚 `--vj-file-icon`（纸张 + 右上折角），目录类型仍走 `--vj-folder-icon`；颜色走 `currentColor`，跟随 tab 文字色
- 选中 tab hover 时底会从浅灰胶囊换成半透明的交互底（`rgba(196,163,90,.14)`，叠在油画上就是暗底），上面刚压好的墨字会沉进去（1.1:1），hover 态把字换回奶油
- 上一版的 tab 墨色规则写成了全局 `[role='tab'][class*='tabActive']`，把会话页头那排视图 tab（对话 / 轨迹 / 用量统计）一起压黑了 —— 它们的选中底是透明的（叠暗色油画），墨字只有 1.1:1；规则收窄到右栏/浮窗容器
- 排队坞（`data-queue-dock`）挂在 composer 栈里、输入卡之外，拿不到输入卡那层墨色 token：「N 条排队消息」走 label-primary 奶油（1.05:1）、队列图标与箭头走 label-tertiary（2.6:1）；坞内文字层级压回墨色 16.08:1 / 6.97:1
- 轮次导航轨（ui-chat TurnNavigator）的普通刻度取 `--dsw-alias-border-l4`，皮肤没定义该 token，浅色主题回落成半透明黑（实测刻度 `rgba(0,0,0,.16)` × 未加载态 `.6`），暗底上等于没有；刻度容器内把该 token 换成皮肤铜金
- 补齐 `--dsw-alias-border-l4`（`rgba(196,163,90,.5)`）：宿主那档最细描边全站都在用（设置里的预设卡 / 插件卡 / 外观方块、输入框、标签、轨迹单元格、右栏引导卡……），原先 1.1~1.4:1 等于没有边框
- `dsh-session-manager` 的「会话管理」弹框底是插件写死的白 / `#f5f5f5`，文字取宿主 `label-*`（皮肤已换成奶油系），于是标题、过滤按钮、行内「打开 / 归档 / 移动至工作区 / 迁移预设」、元信息全糊在白底上（1.1~2.7:1）；弹框内文字层级压回墨色，行内按钮 hover（插件换成 label-primary + `fill-l2` 底）一并覆盖。注意该表是 CSS Module，插件类名必须用 `[class*=...]` 属性选择器，写 `.sm-*` 会被 hash 成 `.xxxx_sm-*` 而匹配不到
- 侧栏「记忆」按钮（mneme `mneme-topentry-native`）自带的底取 `bg-layer-1`（比兄弟按钮暗一档）、边取 `l2`（比兄弟淡），与宿主 `.newSession` 同特异性 —— 谁的样式表后加载谁赢，插件更新后它会漂移；由皮肤把这三条钉成兄弟按钮的值（含收起态）
- `dsh-update-checker` 的「检查更新」页把描边写在内联 style 里（无类名可挂）：分组卡 `rgba(128,128,128,.3)`、行内按钮 `.5`，暗底上 1.5~2:1；按 style 属性文本精确命中并 `!important` 换成铜金

## 0.1.17 — 2026-09-13

撤回 0.1.16：文件名与行内 code 看不清是文字颜色问题，不是底色问题。

- 0.1.16 把右栏面板压成实色底 `#1c1e16` 遮蔽了油画，方向错了。这些容器的底本来就由宿主按浅色主题给：选中 tab 的胶囊取 `--dsw-alias-markdown-tag`（实测 `#f1f3f5`）、正文行内 code 取 `--dsw-alias-markdown-inline-code`（实测 `#fafafa`），而皮肤全局的 `label-primary` 是奶油色 `#f4ead6` —— 落上去只有 1.07:1 / 1.14:1，看着就是「字没了」
- 实底规则撤回（选择器回到改右栏之前的写法），改为只压字色：右栏与浮窗文档预览里的行内 code、以及 dockkit 选中 tab 的文字压回墨色 `#1c1a14`，背景一律不动
- 实测：选中 tab 上打开的文件名 1.07:1 → 15.64:1，正文行内 code 1.14:1 → 16.67:1
- 两条规则都是 `:not([data-ds-dark-theme])` 作用域：暗色主题下这两个容器的底本身是深色（`static-neutral-800` / `bluish-850`），奶油字正确

## 0.1.16 — 2026-09-13（已由 0.1.17 撤回）

打开文件时右侧展开的文件查看区域（右栏）文件名看不清，恢复实色底。

- 右栏面板（宿主 `ui-sidebar-right` 的 `rightbarCol`）底色取 `var(--dsw-alias-bg-base)`，而皮肤为了让对话列露油画把该 token 在 `body` 上设成 `transparent`，于是整块右栏跟着透明，油画直接透上来；文件名走 `label-primary` 奶油色 `#f4ead6`，落在受降场景的亮部只剩约 2:1，看着就是「字融进画里」
- 皮肤原本有一条给「详情列」的实底规则（`[data-pane='details']` / `[class*='detailsCol']`），宿主把这一列换成 `rightbarCol` / `data-rightbar-col` 后规则失效，这正是回归点；选择器改指右栏后恢复 `#1c1e16` 实底
- 实测：文件名 `#f4ead6` 对 `#1c1e16` 为 14.11:1，路径里的目录灰 `#9e9780` 为 5.77:1；全屏文件查看（面板 `position: fixed` 铺满视口）仍是该容器的后代，一并生效

## 0.1.15 — 2026-09-12

浅色主题下目标条（GoalBar）的「进行中的目标」标签看不见，压回墨色。

- 目标条底取宿主浅色 `--dsw-specific-tip`（实测 `#f5f6f7`）；0.1.9 压暗的是 `brand-primary`，宿主后来让这个标签改走 `label-primary`，皮肤全局的奶油色 `#f4ead6` 于是重新落到浅底上，只有 1.1:1，标签整条融进条底
- 目标正文走 `label-primary-dimmed`（浅色主题下是近黑），所以看上去只有标签失踪
- 现按标记属性 `[data-goal-bar]` 在条内把文字层级压回墨色：标签 `label-primary` `#1c1a14`（16.1:1）、hover 态 `label-secondary` `#4a4638`（8.73:1）、图标 `label-tertiary` `#5a5443`（6.97:1）
- 规则同样是 `:not([data-ds-dark-theme])` 作用域，暗色主题下的深底浅字不受影响

## 0.1.14 — 2026-09-12

浅色主题下 todo 面板条目文字过淡，压回墨色。

- 面板底取宿主浅色 `--dsw-specific-tip`（实测 `#f5f6f7`），而皮肤全局的 `label-secondary` 是奶油色 `#c8c0a4`，条目文字只有 1.67:1，几乎糊在底上；现把面板内条目压回深橄榄 `#4a4638`（8.73:1）
- 同时把状态计数 `label-tertiary` 由 `#6a6454` 压到 `#5a5443`（6.97:1），pending 图标 `label-caption` 由 `#7e7866` 压到 `#6a6454`（5.45:1），面板内层级依次为 标题 16.1:1 / 条目 8.73:1 / 计数 6.97:1 / 图标 5.45:1
- 该规则仍是 `:not([data-ds-dark-theme])` 作用域，暗色主题下的深底浅字不受影响

## 0.1.13 — 2026-09-12

「定时任务」侧栏入口对齐宿主按钮样式，并修正浅底卡片上的分裂按钮文字色。

- dsh-timer-agent 的侧栏入口是插件自绘 DOM（透明导航行），插在「新会话」与 mneme portal 的「记忆」按钮之间，后两者都是宿主 `.newSession` 观感，只有它观感断裂；现按其标记属性 `data-dsh-timeragent-entry` 注入同款盒模型（38px 高 / 12px 圆角 / 0.5px 铜边 / elevated 底 / 内容居中 / 14px 字），hover 与 `data-active` 各补一条，收起态对齐宿主 rail 的 36×36 图标位并隐藏文案
- 该覆盖用属性选择器而非插件的 hash 类名，不修改插件源码；皮肤停用即整体失效
- 浅色主题下交付文件卡（`present`）里的「打开 / 展开」分裂按钮底色取皮肤全局 `button-floating-fill`（深橄榄），文字却被 `label-primary` 压成墨色，深底墨字只有 1.8:1；现把两段按钮文字单独拿回奶油色，箭头段 disabled 态仍交给宿主

## 0.1.12 — 2026-09-12

页头「在本地打开」分裂按钮对齐页头样式。

- 官方 ui-open-in-app 的边框与分裂分隔线都取 `--dsw-alias-border-l4`，皮肤没定义该 token（浅色主题下回落到浅灰 hairline），在暗底上完全看不见；现把 l4 指向 `l2`，与「对话管理 / 删除本对话」同款铜金边，分隔线随 chevron 自身的 `border-left` 一同显形
- 胶囊高度 28px → 32px、圆角 14px → 18px，与旁边按钮等高同圆角；主段与箭头段的左右内边距各放宽 4px
- 宿主按应用下发的 PNG 图标换成皮肤自绘的线性文件夹图标（`::before` + mask 描出，颜色跟随按钮文字，hover / 报错态一起变）

## 0.1.11 — 2026-09-12

浅色主题下的文字对比度与宽表格横向溢出。

- 交付文件卡（`present`）与 todo 面板的底色取自宿主浅色主题（`--dsw-static-neutral-50` / `--dsw-specific-tip`），皮肤全局的奶油色 `label-primary` 落在浅底上几乎不可见；改在 `body[data-dsh-815]:not([data-ds-dark-theme])` 下把这两类容器的文字压回墨色，暗色主题不受影响
- 宽表格（渲染器的 `md-table-wide` 钩子）宿主让它 breakout 到整个对话列宽、且非 hover/focus 时 `overflow-x: hidden`，皮肤的气泡边框被穿透、右侧被对话列裁掉；现收回气泡内容盒内并常驻横向滚动
- 该表格规则必须写成 `:global(.md-table-wide)`：CSS Modules 会把裸类名改写成 hash 名，与宿主全局类名对不上会静默失效

## 0.1.10 — 2026-09-04

右下角展签层级下调，不再遮挡输入座等应用 UI。

- 展签 `z-index` 由 30 降到 0，置于应用外壳（`#root` z-index 1）之下、背景遮罩（`body::before` z-index 0）之上
- 输入框等不透明 UI 可正常盖住展签；应用透明间隙处展签仍可见
- 展签本就有 `pointer-events: none`，此次主要消除视觉遮挡

## 0.1.9 — 2026-08-22

浅底/弹层对比与主题色对齐：目标条、对话管理、插件推荐、设置下拉不再糊在错误底色上。

- 输入座「进行中的目标」浅纸底压成暗铜；深色斜杠浮层仍用浅铜
- 对话管理弹层与右侧详情列改为不透明橄榄底，不再透出后面的字
- 插件推荐面板覆盖 GitHub 冷色，改暖橄榄底 + 铜金链
- 设置页原生 select：闭合条橄榄奶油字，option 宣纸墨色；菜单 token / listbox 实色

## 0.1.8 — 2026-08-21

适配 DSH 新版 Composer 输入区：草稿文字改在 `backdrop` 层渲染，输入框文字不再偏浅/被遮挡。

- DSH 更新后输入区改为「透明 `textarea` + `backdrop` 层画字」，草稿正文字符由 `[data-input-backdrop]` 绘制，颜色取 `--dsw-alias-label-primary`（暗色主题解析为浅色）
- 皮肤原先只给 `textarea/input` 设深色，且把 textarea 背景写死成宣纸浅色 `#f3ead4`，形成不透明层盖住 backdrop 里的草稿字
- 本次修复：textarea 背景改回透明（只留深墨 `caret`）；给 `[data-composer-card] [data-input-backdrop]` 显式压回墨色 `#1c1a14`；slash 命令 token 与引用 chip 在浅纸底压成暗金/深橄榄

## 0.1.7 — 2026-08-21

为了减少侧边栏对工作区历史空间占用，决定移除这一块图片的显示。

## 0.1.6 — 2026-08-16

斜杠引 skills 的候选菜单换回深色不透明底 + 浅色文字，浮层文字不再糊在油画底上。

- 输入座 overlay 浮层（`role='listbox'` 斜杠菜单与 popupSelect 卡片）重绑 token：`--dsw-specific-menu` 改为不透明 `#2c2e24`，文字换回奶白/铜灰浅色
- 浮层边框收一道铜色细线，与对话框、普通菜单取一致外表

## 0.1.5 — 2026-08-15

Cordis 底栏插件面板不再透出油画。

- `[data-slot='sidebar.footer.action']` 内 `--dsw-alias-bg-base` 改为实色 `#24261c`

## 0.1.4 — 2026-08-15

中文年份按位读，不当大数。

- 展签与文案：`公元一千九百四十五年` 改为 `公元一九四五年`
- 同步 `NOTICE` / README / `skin.json` / `package.json` 画名读法

## 0.1.3 — 2026-08-15

史料展签、标题栏铜金收边与宣纸输入框展示层强化。

## 0.1.2 — 2026-08-15

npm README 预览图改用 GitHub 绝对地址。

## 0.1.1 — 2026-08-15

展签分行；npm 包带 README 预览图。

## 0.1.0 — 2026-08-15

首发：`@lengduan/dsh-client-ui-skin-815`，Web GUI 1945 终战史料皮。
