# 珏 JUE · 玉食 — 动画清单（v23）

总原则：GSAP 动效只使用 `transform`、`opacity`、`clip-path`；统一缓动 `cubic-bezier(0.22, 1, 0.36, 1)`（GSAP `power3.out` / `expo.out` 同族）；移动端位移幅度约减半；`prefers-reduced-motion: reduce` 时关闭全部非必要动画与视差，动态背景只保留静态渐变。

| # | 动画名 | 触发 | 属性 | 时长 | 缓动 | 选择器 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Hero 雾气入场 | 首次进入品牌主页 | `opacity 0→1`、`scale 1.04→1` | 1.55 s | `power2.out` | `.hero-mist` |
| 2 | Hero 云母光晕晕开 | 首次进入品牌主页 | `opacity 0→1`、`scale .94→1` | 1.35 s | `power2.out` | `.hero-halo` |
| 3 | Logo 玻璃牌匾弹入 | 首次进入品牌主页 | `opacity 0→1`、`scale .92→1` | 1.00 s | `expo.out` | `.hero-logo-plate` |
| 4 | Logo 高光扫过 | 与牌匾入场衔接 | `xPercent -160→165`、`opacity 0→1→0` | 0.90 s | `power2.inOut` | `.logo-shine` |
| 5 | Hero 标题逐行上移 | 首次进入品牌主页 | `yPercent 110→0`、`opacity 0→1`、stagger 0.11 s | 0.95 s | `expo.out` | `.hero-title .line-inner` |
| 6 | Hero 英文题记上移淡入 | 首次进入品牌主页 | `y 24→0`、`opacity 0→1` | 0.65 s | `power3.out` | `.hero-en` |
| 7 | Hero 双按钮上移淡入 | 首次进入品牌主页 | `y 24→0`、`opacity 0→1` | 0.62 s | `power3.out` | `.hero-actions` |
| 8 | Hero 预订提示淡入 | 首次进入品牌主页 | `y 24→0`、`opacity 0→1` | 0.50 s | `power3.out` | `.hero-note` |
| 9 | 导航条入场 | DOM 初始化 | `y -12→0`、`opacity 0→1` | 0.75 s | `power3.out` | `.site-header` |
| 10 | 导航玻璃自动扫光 | CSS 动画，循环 | `translate3d(-84%→74%)` | 13 s 循环（58% 处开始） | `cubic-bezier(.22,1,.36,1)` | `.nav-glass::before` |
| 11 | 菜单展开 | 点击 `.menu-toggle` | 背景 `opacity 0→1`；面板 `opacity 0→1`、`scale .96→1`、`y -12→0` | 0.42–0.55 s | `power3.out` / `power2.out` | `.menu-backdrop`、`.menu-panel` |
| 12 | 菜单项 stagger 入场 | 菜单展开时 | `y 24→0`、`opacity 0→1`、stagger 0.08 s | 0.48 s | `power3.out` | `.menu-link`（6 项：品牌主页 / 产品系列 / 品牌理念 / 实诚包装 / 工艺标准 / 加微信预订） |
| 13 | 三横线变 X | 菜单展开 / 收起 | 上下线 `y ±6.5` + `rotate ±45deg`；中线 `scaleX→.2` + `opacity→0` | 0.30 s | `power2.inOut` | `.menu-toggle .bar` |
| 14 | 菜单收起反向 | 再次点击 / 点遮罩 / Esc / 点任意菜单项 | 条目 `y 0→14` + `opacity→0`；面板 `scale→.96`、`y→-10`、`opacity→0`；背景 `opacity→0` | 0.18–0.30 s | `power2.in` / `power2.inOut` | `.menu-link`、`.menu-panel`、`.menu-backdrop` |
| 15 | 菜单面板扫光 | 菜单面板展开 | `translate3d(-82%→74%)`（v10 降低亮度） | .95 s | `cubic-bezier(.22,1,.36,1)` | `.menu-panel.is-shining::before` |
| 16 | 页面切换：旧页退出 | 路由切换 | `opacity→0`、`scale→.98`、`y→-10`（口味 pager 为 `∓28`，移动端减半） | 0.30 s | `power2.in` | `.view.is-active`（旧） |
| 17 | 页面切换：新页进入 | 路由切换 | `opacity 0→1`、`scale .96→1`、`y 20→0`（pager 方向 `±24`，移动端减半） | 0.45 s | `power3.out` | `.view.is-active`（新） |
| 18 | 口味主视觉入场 | 进入任一口味页 | `scale 1.08→1`；`clip-path inset(8% 7% 8% 7% round 38px)→inset(0 round 24px)`（移动端 31→20px） | 1.05 s | `expo.out` | `.flavor-visual` |
| 19 | 口味标题上移 | 进入任一口味页 | `yPercent 110→0`、`opacity 0→1` | 0.92 s | `expo.out` | `.flavor-title .line-inner` |
| 20 | 口味小标签淡入 | 进入任一口味页 | `y 14→0`、`opacity 0→1`（移动端减半） | 0.55 s | `power3.out` | `.flavor-tag` |
| 21 | 口味短文案上移 | 进入任一口味页 | `y 24→0`、`opacity 0→1`（移动端减半） | 0.72 s | `power3.out` | `.flavor-sub` |
| 22 | 三条亮点 stagger | 进入任一口味页 | `y 24→0`、`opacity 0→1`、stagger 0.12 s | 0.62 s | `power3.out` | `.flavor-point` |
| 23 | 价格与预订按钮 | 进入任一口味页 | `y 20→0`、`opacity 0→1` | 0.62 s | `power3.out` | `.flavor-actions` |
| 24 | 口味页脚注 / 上下切换 | 进入任一口味页 | `y 18→0`、`opacity 0→1` | 0.52–0.58 s | `power3.out` | `.flavor-note`、`.flavor-pager` |
| 25 | 滚动进入视口 | 元素进入视口 82–86% | `opacity 0→1`、`y 50→0`、`scale .96→1`（移动端 y25 / .98）；分组 stagger 0.12 s | 0.80 s | `power3.out` | `[data-reveal]`、`[data-reveal-group] .reveal-child` |
| 26 | 玻璃 hover 高光 + 轻放大 | 鼠标 hover / 键盘 focus | 局部微光扫过 `translate3d(-82%→74%)`（透明度约 0.24）；`scale 1→1.02` | .9 s / 0.35 s | `cubic-bezier(.22,1,.36,1)` | `.glass:hover::before`、`.interactive-glass::before`、`.interactive-glass` |
| 27 | 玻璃按压高光 | 指针按下 | `scale .97`；局部微光快速闪一下（.32 s），460 ms 后自动移除 `.is-shining` | 0.25–0.32 s | `cubic-bezier(.22,1,.36,1)` | `.interactive-glass.is-pressed`、`.is-shining` |
| 28 | 复制成功反馈 | 点击「复制微信号」 | 文案 →「已复制」；`is-copied` 背景与高光；2.4 s 后复原 | 2.4 s | CSS `var(--ease)` | `#copyWechat`、`.copy-label` |
| 29 | 口味视觉 3D 倾斜 | 细指针在视觉卡内移动 / 离开 | `rotationX ±2.6°`、`rotationY ±3.25°`（quickTo 跟随），离开回 0 | 0.60 s | `power3.out` | `.flavor-visual` |
| 30 | 列表箭头右移 | hover 口味索引 / 按钮 | `translateX(3–6px)` | 0.35–0.45 s | `var(--ease)` | `.btn:hover svg`、`.flavor-index-link:hover .fi-arrow` |
| 31 | 背景云母主光呼吸 | CSS 动画，循环 | `translate(-50%,-50%) scale .97→1.055` 与位移；`opacity .76→1` | 46 s，alternate | `ease-in-out` | `.bg-orb--mica` / `bgMica` |
| 32 | 背景暖金光斑漂浮 | CSS 动画，循环 | `translate3d(-3%,2%,0)→(3%,-3.4%,0)`；`scale .97→1.06`；`opacity .66→.94` | 42 s，alternate | `ease-in-out` | `.bg-orb--gold` / `bgDriftA` |
| 33 | 背景珍珠光斑漂浮 | CSS 动画，循环 | `translate3d(2%,-2%,0)→(-3%,3%,0)`；`scale 1.03→.96`；`opacity .70→.96` | 57 s，alternate | `ease-in-out` | `.bg-orb--pearl` / `bgDriftB` |
| 34 | 背景低位暖光呼吸 | CSS 动画，循环 | `translate3d(-2%,1%,0)→(3%,-2.5%,0)`；`scale .96→1.07`；`opacity .62→.90` | 36 s，alternate-reverse | `ease-in-out` | `.bg-orb--ember` / `bgEmber` |
| 35 | 背景金丝线摆动 | CSS 动画，循环 | `rotate(-.7deg→.8deg)`、`scale 1.01→1.035`、微量平移 | 58 s，alternate | `ease-in-out` | `.bg-silk` / `bgSilk` |
| 36 | 背景光尘缓慢漂移 | CSS 动画，循环 | 粒子 `translate3d(0,0,0)→(dx,dy)` 与 `opacity .32→.82`；整层漂移 1.3% / -.9% | 粒子 44–60 s；层 64 s，alternate | `ease-in-out` | `.bg-dust i`、`.bg-dust` |
| 37 | 背景轻微滚动视差 | 页面滚动 | `yPercent 0→-4`，scrub 1.2 | scroll-scrubbed | `none` | `.bg-art`（GSAP ScrollTrigger） |
| 38 | 包装盒入场 | 包装页盒子进入视口 86% | `opacity 0→1`、`scale .96→1` | 0.90 s | `power3.out` | `.package-visual`（ScrollTrigger，块级） |
| 39 | 包装 Logo 轻扫光 | 与盒子入场衔接 | SVG 蒙版内 `rect` `x -130→640`、`opacity 0→1→0`，只露印刷标识笔画 | 1.00 s + 0.22 s | `power2.inOut` / `power2.out` | `.pkg-logo-glint`（仅合珏印 mask 内） |
| 40 | 包装故事逐句滚动 | 每一句进入视口 82% | 逐句 `opacity 0→1`、`y 46→0`；同一批进入时 stagger 0.12 s（ScrollTrigger.batch） | 0.90 s / 句 | `power3.out` | `.packaging-line` |
| 41 | 产品系列顶部标题逐行 | 进入产品系列页 | `yPercent 110→0`、`opacity 0→1`、stagger 0.10 s | 0.95 s | `expo.out` | `.series-hero-title .line-inner` |
| 42 | 产品系列大图展开 | 每个 `.series-item` 进入视口 76% | `opacity 0→1`、`scale 1.08→1`（移动端 1.05）、`clip-path inset(12% 9% 12% 9% round 24px)→inset(0% 0% 0% 0% round 24px)` | 1.15 s（移动端 0.95 s） | `expo.out` | `.series-art` |
| 43 | 产品系列口味名 | 与同块大图触发 | `yPercent 110→0`、`opacity 0→1` | 0.95 s | `expo.out` | `.series-name .line-inner` |
| 44 | 产品系列短文案 / 价格淡入 | 与同块大图触发 | `y 24→0`、`opacity 0→1`，kicker / 描述 / 价格脚注依次错开 0.08 s | 0.65 s | `power3.out` | `.series-kicker`、`.series-desc`、`.series-foot` |
| 45 | 产品系列亮点 stagger | 与同块大图触发 | `y 18→0`、`opacity 0→1`、stagger 0.12 s | 0.55 s | `power3.out` | `.series-points li` |
| 46 | 产品系列 hover / focus 互动 | hover / focus-visible `.series-item` | 内卡 `translateY(-6px)`；图片 `scale(1.04)`、边框提亮、玻璃扫光移动并出现「查看详情 →」；按下内框 `scale(.97)` 并闪一下扫光 | 0.5–1.15 s；提示 .32–.4 s | `cubic-bezier(.22,1,.36,1)` | `.series-inner`、`.series-art svg`、`.series-visual`、`.series-cta` |
| 47 | 品牌理念大标题逐行 | 回到/进入品牌理念页 | `yPercent 110→0`、`opacity 0→1`、stagger 0.12 s | 0.95 s | `expo.out` | `.brandnote-title .line-inner` |
| 48 | 品牌理念逐行文案 + 落款 | 同上（同一 ScrollTrigger 时间线） | 做精 / 做强 / 做实三句与品牌信条两句 `y 26→0`、`opacity 0→1`、stagger 0.12 s；落款最后淡入 | 0.65 s / 句；落款 0.55 s | `power3.out` | `.brandnote-line`、`.brandnote-signature` |
| 49 | 品牌理念插画展开 | `.brandnote-art` 进入视口 82% | `opacity 0→1`、`scale 1.045→1`、`clip-path inset(7% 6% 7% 6% round 32px)→inset(0% 0% 0% 0% round 32px)` | 1.10 s | `expo.out` | `.brandnote-art` |
| 50 | 首页故事落款前新增两行 | `.story-lines` 进入视口 82% | 组内三句依次 `opacity 0→1`、`y 50→0`、`scale .96→1`、stagger 0.12 s | 0.80 s / 行 | `power3.out` | `.story-lines .story-line`（`[data-reveal-group] .reveal-child`） |
| 51 | 首页底部品牌标准 | 标签 / 玻璃三栏进入视口 | `opacity 0→1`、`y 50→0`、`scale .96→1` | 0.80 s | `power3.out` | `.home-standard-label`、`.home-standard-band`（`[data-reveal]`） |
| 52 | 预订流程三步入场 | `.booking-steps-list` 进入视口 82% | 三个玻璃胶囊依次 `opacity 0→1`、`y 50→0`、`scale .96→1`、stagger 0.12 s；上方小标签淡入 | 0.80 s / 步 | `power3.out` | `.booking-steps-label`、`.booking-step` |
| 53 | 产品系列二级菜单展开 / 收起 | 桌面 mouseenter / key focus；移动端点主项展开 | 容器 `grid-template-rows 0fr→1fr`（高度）、`opacity 0→1`；四个子项 `translateY(-8px→0)` + `opacity 0→1`，延迟 0 / 90 / 180 / 270 ms；caret 旋转 180° | 高度 / 透明度 .40 s；子项 .38 s（stagger 90 ms） | `cubic-bezier(.22,1,.36,1)` | `.menu-has-sub.is-open .menu-submenu`、`.menu-submenu-item`、`.menu-caret` |
| 54 | QR 框轻微扫光 | 预订页常驻，CSS 动画循环 | `.qr-shell::before` 从 -84% 扫到 74% | 12 s（64% 后开始） | `cubic-bezier(.22,1,.36,1)` | `.qr-shell::before` |
| 55 | 手绘配图 / Logo / 包装滚动视差 | `animation-timeline: view()`（支持时） | `translate` 0 12px → 0 -12px（卡片为 ±6px） | 随滚动 | linear | `.story-sketch svg`、`.craft-sketch svg`、`.hero-logo-plate svg`、`.package-svg`、`.brandnote-illustration-svg`、`.series-hero-art svg`、重要 `.glass` 卡片 |

## Reduced-motion

`@media (prefers-reduced-motion: reduce)` 将 CSS transition / animation 压到 0.01 ms，并显式停止 `.bg-orb`、`.bg-silk`、`.bg-dust`、`.nav-glass::before` 的动画、复位 `.bg-art` 的视差变换；JS 初始化与运行中切换时都会跳过或取消 GSAP 入场、滚动揭示、3D 倾斜与背景视差。产品系列页的 `.series-art` / `.series-name` / `.series-points li`、包装页六句 `.packaging-line`、品牌理念页 `.brandnote-*` 与新故事行都直接显示终态；静态渐变、四张手绘口味主视觉、包装盒、感谢卡与品牌概念插画保留。

v6.2 仅做流畅度优化，不新增动画：小尺寸玻璃控件的 backdrop-filter 由 48px 降至 24px（移动端主玻璃 36px、小控件 24px），大面板保持 48px；去掉背景光斑冗余的 18px 模糊滤镜；玻璃层加 `contain:paint`；`html` 加 `scrollbar-gutter:stable`。视觉与动效、停用逻辑不变。

v6.3 仅修复菜单面板滚动条：`.menu-panel` 隐藏原生滚动条并约束扫光伪元素的高度，按视口高度分档收紧菜单项间距；当时动画参数不变，随后 v8 调整为高度 / 透明度 0.40s、子项 0.38s、stagger 90ms。

v7：新增具体定价、系列页 hover/focus 互动（上浮、scale 1.04、亮边、查看详情提示）与故事/工艺/系列首屏的手绘 / 光环配图；QR 外框改玻璃。v8：全站玻璃统一 52px（移动端 24px）并加厚高光与外投影，扫码仍保持可解码；二级菜单高度 / 透明度 / 子项同步 0.40s / 0.38s、ease `cubic-bezier(.22,1,.36,1)`、stagger 90ms；新增页面切换与菜单展开的缓慢扫光。v9：增加深灰黑区块节奏、内层细线框 / 浅玻璃层、阴影与 view() 轻微视差；标题与配图放大；`prefers-reduced-motion` 下视差和动画保持停用。

v9.1：品牌理念页底部「STANDARD / 品质底线」三栏使用既有 `[data-reveal]` / `[data-reveal-group]`（0.8s，0.12s stagger），预订页食用提示只做静态小字，系列顶部小标使用同一单元素 reveal；未新增动画类型。

v10：移除页面切换时对全部玻璃的 `.is-sweeping` 扫光（JS 与触发均不再使用）；扫光透明度与时长收敛（hover .9s、点击 .32s）。产品系列大图卡的 `backdrop-filter` 设为 `none`，只保留 `transform` 过渡与 ScrollTrigger 既有的 transform / opacity / clip-path 动画，不新增 width / height / top / left 动画；没有新增裸 scroll 监听（ScrollTrigger 自行用 rAF）。导航 / Logo 牌、预订深茶黑玻璃只换材质，不改动效结构；黑金反色二维码仅换图片内容。

v11 / v11.1：不新增动画结构。删去全宽导航条；Logo 与菜单按钮改为 `position:fixed`，没有滚动 / 鼠标视差。新增首页品类小字为静态文字；品牌故事 5 行仍是既有 `.brandnote-line` 的 0.12s stagger reveal（整组仍是原来的 ScrollTrigger 时间线）。菜单、四口味、包装、故事滚动、工艺、定价、预订与其余动画保持 v10。

v12：新增独立的环境音开关，不接入 GSAP 时间线；开关滑块仅使用 transform / background-color 的轻微过渡，不参与页面滚动或切换。v13：环境音改为慢速和弦长音垫（每 10.5–15s 换一次和弦，和弦内 4 个慢包络音符，10.5s 级重叠；主增益 0.11，2.8s 淡入，1.2s 淡出，1.3s 后关闭 AudioContext），删除了 v12 的钟琴随机音、LFO 与 detune 振荡。菜单面板的右 / 上位置改贴右上按钮，仍只是位置和 max-height 调整，菜单展开 / 收起、子项 stagger 与扫光动画结构不变。


v14：响应式适配（≤768px）不新增动画结构；原有 GSAP 位移/缩放幅度通过断点 760→768 继续在移动端减半，滚动 depthDrift 使用独立的减半 keyframes（±12→±6、±6→±3）；`prefers-reduced-motion` 原规则未动。液态玻璃只改 blur，不改过渡。

v15：只替换四张产品主视觉的 SVG 纹理与配色，未改动画、交互逻辑或页面背景。


v16：局部最终微调不增加新时间线。品牌理念新增句并入原有 `.brandnote-line` 的 0.12s stagger；包装六句继续用原逐句 batch reveal（0.12s）与同一移动/缩放结构，只换字号、颜色、间距与盒卡位置；菜单环境音开关仍使用原有开关过渡。环境音重写只改 Web Audio 节点（5 个长音 + 5 个慢 LFO，无噪声/卷积），仍用 4.2s 淡入与 2.6s 淡出，无新增页面动画。

v17：菜单只改宽度、圆角、字号、字重、分隔线和 padding；打开/关闭 GSAP、子项 90ms stagger 与液体玻璃交互结构均未改。


v18：包装六句保持原逐句 batch reveal（0.12s stagger），只换字体与层级；品牌理念重排为 9 句后仍共用原 `.brandnote-line` 的 0.12s stagger，顺序与句数已同步到 DOM；删除页脚收尾段落（无动画）；删除环境音开关与全部 Web Audio 代码和淡入淡出时间线。


v19：包装区新增三块磨砂纸小包装与一句已进入原 `.packaging-line` 列表的感谢卡说明；仍使用原有逐句滚动淡入/0.12s stagger，不新增时间线。两者均为静态 SVG，无 hover、无自动播放动画。


v20：仅重画三袋磨砂纸独立包装并移到贺卡上方（桌面绝对定位，≤768 进入 box→bags→card 的独立 grid 行）；纯静态 SVG，无新增动画、无 hover；原包装文案逐句淡入与说明句保持。


v21：工艺页由四步增为五步，新步骤沿用既有 `.craft-step.reveal-child` 的 0.12s stagger 逐卡淡入上移，删除左栏底部配图（不再有对应 reveal 元素）；桌面几何与间距收紧，未新增动画。


v22：三袋小包装的静态 SVG、CSS、预览与生成器全部移除（无对应动效）。工艺页左下方新增静态手绘工艺 sketch（`data-reveal` 走既有的淡入上移动画，无新时间线）；五步卡片动画结构不变。页脚仅尺寸/阴影调整，未改动画。


v23：仅页脚窄条样式与工艺草图第 01 步图形更新；无新增动画，原五步卡片与草图 reveal 均未改。
