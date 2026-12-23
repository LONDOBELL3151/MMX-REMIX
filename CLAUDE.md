# MMX-REMIX — MaxFoot Shopify Theme（Claude Code 开机手册）

> 这是 Claude 每次新对话的**自动加载**手册。只放"最快进入工作状态"的硬规则 + 导航指针。
> **深度文档一律去 `README.md`**（21 节 + 附录，覆盖 90+ sections、全部规范与踩坑）。
> 本文件与 README 不一致时：本文件是较新的权威（mf25-stitch 工作未收进 README）。

## 0. 项目速览（30 秒）

- **是什么**：MaxFoot 美国电三轮/通勤车品牌 Shopify 主题。调性黑 + 黄 `#FFC000`，**不蓝、不 playful**。
- **唯一编辑目录**：`C:\Users\Coulson\Desktop\MMX-REMIX`（本仓库）。
- **绝不碰**：`Desktop\maxfoot-theme\`（legacy 备份）、`Desktop\dawn\`（Dawn 原版 workspace，**不是**本工程）。
- **同步链路**：`git push origin main` → GitHub → Shopify GitHub 整合 → CDN。**经常卡 5+ 分钟**；看到 `Update from Shopify for theme MMX-REMIX/main` bot commit 属正常。
- **设计稿**：根目录 `pdp-mockup-*.html`（mf25-stitch 的设计来源，已在 `.gitignore`，仅本地参考）；`stitch_mf_35_trike_pdp_design.zip`（mf35-stitch 设计源，**未 gitignore——commit 前决定是否纳入**，当前仅解到 `temp_mf35_design/` 用作设计参考）。
- **规模实测**：150 sections（147 liquid + 3 group）、65 templates（含 `customers/` 7 个账户模板 + `product.electric-dirt-bike.json` + `product.mf-35-stitch.json` + `page.black-friday.json` + `page.christmas.json` + `collection.mf-33.json`）、98 snippets、150 assets、**31 种语言 locale**。

## 1. 新对话开机序列

1. `cd C:\Users\Coulson\Desktop\MMX-REMIX` —— 先确认路径（系统 workspace 默认在 dawn，不在本工程）。
2. `git status` + `git log --oneline -10` —— 识别本地改动 vs 远程 bot commit；本地落后 origin 时先 `git pull --rebase`。
3. 改动涉及 `mf25-stitch-*` → 先读共享样式 `snippets/mf25-stitch-styles.liquid`（该家族的唯一 CSS 源）再看对应 section。
4. 需要全局上下文/规范细节 → 读 `README.md`（目录见其 §目录）。
5. 改完跑验证（§3）→ commit + push（格式见 §2）。

## 2. 硬规则（commit+push 前必须满足）

- **theme check 零 error**：`shopify theme check --fail-level error`（整主题跑 1-2 分钟；已存在的 locale/bot 相关 pre-existing error 与本次无关）。**标准：本次改动的文件零 error 零 warning**。
- **commit 格式**：`feat|fix|refactor|docs|style|chore(scope): subject`。scope = section/文件名（如 `mf25-stitch-bundle`）；subject ≤50 字符、动词现在时、小写开头；body 写 **why**。
- **push 前**：`git fetch origin main` 看有无 bot commit → 有则 `git pull --rebase` 再推。push rejected → rebase 是常态。bot commit 可 `git push --force-with-lease` 覆盖。
- **不要删**：`index.json` / `product.json` / `page.json` / `collection.json`（Shopify fallback，删了 bot 会 auto-restore 制造噪音 commit）。
- **改 schema 后**：Shopify admin 里旧 section instance 仍引用旧字段 → 需用户 reset / 删了重加。GitHub 整合不重 process 时，`--force-with-lease` 或改个 literal 值触发。
- **文档同步（硬性）**：结构性改动（新增/删 section/template、新模式/坑、数量或命名变化）必须同步 `README.md` + 本文件。文档漂移 = 踩坑（例：首页实测 14 sections 非 13、主题实测 31 语言非单语言）。

## 3. 验证清单（改完 commit 前）

1. `shopify theme check --fail-level error` → 本次文件零问题。更快只查改动文件：`--output json` 输出 + python 过滤（命令见记忆 `liquid-section-rules.md`）。
2. 涉及 about-*/schema 字节 → `python C:\Users\Coulson\AppData\Roaming\npm\validate-about-schemas.py`。
3. `git status` 确认没误加 `_debug\`、mockup html（已在 .gitignore）。
4. **结构性改动 → 同步文档再 commit**：新增/删 section/template、新模式/坑、数量或命名变化 → 更新 `README.md`（§10/§11 列表、§15 坑、附录）与本文件（§0 计数、§5 家族）。

## 4. Section / Liquid / CSS 规范

- section 标准结构、schema 规范、媒体模式、blocks limit、presets → README §6.5 / §7 / §17.2。
- `assign s = section.settings` 必须放在 section 顶部 liquid 块第一行。
- **blocks 渲染必须按 `block_order` 输出**（`{%- for block in section.blocks %}` 主循环 + case 分发），不写死位置；多 block 要放同一 form 内时用 `{%- capture -%}` 预收集再统一输出。
- **重构 section 保留原 class / HTML 结构 / 标签**（CSS 依赖它们），改结构前先 grep 对应 CSS。
- `<img>` 必须带 width/height —— 用 `image_tag` filter（自动带 w/h + 响应式 srcset）。
- schema 按**字节**算：`header.content`/`label` ≤50，`info` ≤150（em-dash `—` = 3 字节）。
- `| t` 的 `default:` 会被 locale 文件覆盖。**主题含 31 种语言 locale**（README 的"单语言→硬编码"已过时）：用户可见文案要么走 locale key，要么确认当前市场语言，别默认是英文。
- 单 CTA 原则；标题 `font-weight:900` + uppercase 是 DNA（不为对齐降重，改 line-height）。
- CSS 不塞 `<div style>`；走 `assets/` 文件或共享 snippet。媒体字段必带 `info` 说明推荐尺寸。
- 新 section 的 schema 必带 `presets`，否则 editor "Add section" 搜不到。

## 5. README 未收录的新 section（最新工作）

- **`about-mission.liquid`**：about-us 家族新增（README §10.7 没列），**且正挂在线上**：`page.about-us.json` 的 `mission_text` 用的是它，不是 README 附录 A 写的 `about-mission-pillars`。
- **首页模板实测**：`index.json` 实际 **14 个 sections**，含 **2 个 hero**（`hero` + `hero_NijgLE`）——README §10.2 说 13 个 / 1 个 hero 是旧数据。改首页先看 `templates/index.json` 实际构成。
- **mf25-stitch 家族**（8 个）：`mf25-stitch-bundle` / `-confidence` / `-feature` / `-gallery` / `-performance` / `-reviews` / `-size` / `-specs`，全部挂在 `templates/product.mf-25-stitch.json`（MF-25 Stitch PDP）。
- **confidence section**（bundle 之后）：信任条（Warranty / Shipping / Customer Service），块驱动（icon select → shield/truck/headset SVG + title/sub），设计源 `pdp-mockup-mf25.html` 的 CONFIDENCE BAND。
- **共享 CSS**：section 顶部 `{% render 'mf25-stitch-styles' %}`（唯一源，含全部 `.mf25-*` 样式）。**例外**：`mf25-stitch-performance.liquid` 自带一份内联 copy（历史遗留，勿再复制）。
- **bundle section 关键点**（已实现）：
  - 每个 item = `product_1/2/3`（关联商品）+ `image_1/2/3`（1:1 上传，空则回退商品主图）+ `item_1/2/3`（自定义短文案，空则回退商品标题）。
  - "Add Bundle to Cart" = POST `/cart/add.js`，加**主产品（跟随 `#pdp__form` 已选变体，回退默认）+ 全部关联产品**，刷新 `cart-drawer`。JS 模式参考 `sections/mf-pdp-accessory-bundles.liquid`（同款 data-items JSON + cart drawer renderContents）。
  - `Total Value` = 三个关联产品 `selected_or_first_available_variant.price` 之和（渲染删除线），位于 Price 上方。
- **加购/购物车机制**：cart-drawer + `window.routes.cart_add_url`；`assets/maxfoot.js` 处理变体选择（更新 `.product-variant-id` hidden input）；`assets/product-form.js` 是 main-product 加购参考。

### 5.1 swoope 家族（electric dirt bike 子品牌 PDP，最新工作）

- **背景**：MaxFoot 旗下 electric_dirt_bike 子产品线（独立子品牌 **SWOOPE**），设计稿在 `electric_dirt_bike_pdp/`（gitignore 之外、独立归档）。与 MaxFoot yellow `#FFC000` 调性刻意不同：**Electric Lime `#C3F400` + Carbon Black `#0E0E0E` + Glassmorphism**，定位"Hyper-Performance Tech"。
- **6 个 section + 1 共享样式**：挂在 `templates/product.electric-dirt-bike.json`，PC 端全部：
  - `swoope-hero`：**本模板的主商品区**（不是装饰 hero）。直接从 `product` 对象读取数据——标题默认 = `product.title`（可 `heading_override`）、价格 = `product.price`（compare_at_price 划掉 + "On Sale" badge）、描述默认 = `product.description`（可 `description_override`）、变体选择器自动循环 `product.options_with_values`，买按钮走 Shopify `<product-form>` + AJAX 加购 + `payment_button`。bg 大图 fallback `product.featured_image`。Spec blocks（80HP/60Miles/240lbs）保留为装饰性 hero 数值（不走 product 数据）。
- **Color 走外联**：hero 上的 Color 行读 `product.metafields.custom.product_family.value.members`（同 MF-XX 模式，见 `snippets/pdp-color-family.liquid`）。每个 family member 是一个独立 Product —— 色卡渲染成 `<a href="{{ member.url }}">`，点 = 跳到对应 PDP；当前 product 渲染为非交互 `<span>` 加 ring。**没设置 product_family 时降级到 in-page Color radio swatch**（向后兼容）。其他非 Color 选项（Tire 等）保留 in-page 变体下拉 + 前端变体切换。
  - `swoope-performance`：玻璃面板 + 3 档 power slider (Eco/Trail/Track)，slider 拖动实时联动 mode 名 + HP 数字 + 当前档高亮。`mode` block (name + hp)。
  - `swoope-terrain`：3 栏 ride profile 卡（Enduro/Trail/Racer），居中标题。`card` block (heading + body)。
  - `swoope-mechanical`：4 栏 spec 卡（Motor/Battery/Suspension/Brakes），每卡可选 top image + icon select (motor/battery/frame/suspension/brakes/layers/water)。`card` block。
  - `swoope-quality`：左右两栏（左 text + 右带 lime glow 的 feature 卡）。`feature` block (icon + title + body)。
  - `swoope-app`：左右两栏（左 text + App Store/Google Play CTA + 右 phone 截图，带 lime glow）。无 block。
- **swoope-hero 表单 ID = `#swoope-hero__form`**（不是 `#pdp__form`），避免 `assets/maxfoot.js` 误绑——后者只对单选项产品有效，多选项会写出错的 variant id。变体切换、价/库存/可用性联动、bg 图随变体切换，全部由 hero 内置 JS 走（用 `<script type="application/json">` 一次性把全 variants dump 给前端）。
- **共享 CSS**：`snippets/swoope-styles.liquid`（唯一源，含 design tokens：Sora/Inter/JetBrains Mono + Carbon Black/Electric Lime tokens + glass panel utility + shared button/head/spec styles）。**所有 swoope section 顶部 `{% render 'swoope-styles' %}`**，不内联 copy（吸取 mf25-stitch-performance 的教训）。
- **swoope 走 Reserve Now 模式**：`swoope-hero` 加购按钮文案 "Reserve Now — {{ price }}"（非默认主题的 "Add to Cart"）。如要让其他产品复用此 section，文案会自动降级到 "Add to Cart"（条件判断 `product.template_suffix == 'electric-dirt-bike'`）。
- **类名前缀**：所有 class 用 `.sw-*`（区别于 mf25 的 `.mf25-*`），避免两家族样式互相污染。

### 5.2 mf35-stitch 家族（MF-35 折叠三轮 PDP，Kinetic Volt Light 设计系统）

- **背景**：MF-35 = MaxFoot 新款**低价高性价比折叠三轮**。设计稿 `stitch_mf_35_trike_pdp_design.zip`（desktop light + mobile）已交付到仓库根目录；**仅本地参考**——是否纳入 git 暂未定。
- **设计系统**：与 mf25-stitch（Kinetic Volt **暗**）成对的 **Kinetic Volt Light**：白底 + Volt Yellow `#FFC000` 点睛 + Obsidian Black `#0F1115` 字 + 浅灰 `#F8F9FA` chassis 表面。字体 Oswald (display) / Space Grotesk (body) / JetBrains Mono (metrics)。调性轻量级、可亲、"瑞士表精度"。
- **5 个 section + 1 共享样式 snippet + 1 模板**：挂在 `templates/product.mf-35-stitch.json`：
  - **`mf35-stitch-performance`**：4 卡片 metric 网格（block-driven max 8，icon select + 大数字 + unit + 标题 + 描述 + 底部 mono 标签 2 行）。预设 4 卡：750W Peak Hub Motor / 55-75MI Tested Range / 400LBS Gross Payload / 10SEC Quick-Fold Action。
  - **`mf35-stitch-feature`** ×3：6/6 split 图文面板（settings-driven，无 blocks——`desktop_layout` 选 image_left/right 切换图文换位；kicker + heading + body + image + 2 stat boxes + 2 bullets + image caption）。3 个实例分别是：折叠铰链（image_right）/ step-thru 14.5"（image_left）/ 差速器（image_right）。
  - **`mf35-stitch-size`**`：7/5 split。左 blueprint SVG（Obsidian 黑底 + 黄色虚线标注 standover 14.5" / wheelbase 46.5" / total length 66.9"） + 身高 range slider（59-74 英寸，4'11"-6'2"，实时显示 ft'in + cm + 切换 Ideal/Tall/Short verdict 文案）；右 spec 表 9 行（block-driven max 16 `row` block，每行 attribute + value）+ mono footer link。预设填满 MF-35 全套规格。
  - **`mf35-stitch-compare`**：居中标题 + 横向滚动 3 列对比表（MF-35 winner 列黄边 + 浅黄背景 `#FFFBEB`，对比 Lectric XP Trike + Addmotor Citytan）。block-driven max 12 `row` block，每行 attribute + mf35_value + comp_1_value + comp_2_value + 可选 ✓/✕ 标记。预设 7 行：Direct Factory Price / Folding Portability / Rear Cargo Basket / Differential / Carrying Capacity / Standover / Warranty。
  - **`mf35-stitch-sticky-buy`**`：底部 fixed sticky bar（z-index 40，背景白色 + 16px backdrop-blur）。左 product 缩略图 + 标题 + 价格（`current_variant.price`，当 `compare_at_price > price` 时显示删除线 + `Save $X` badge）。右 mono trust 文字 + Volt Yellow CTA 按钮（"ORDER NOW • SAVE $500"）。IntersectionObserver 监听首个 `.mf35-size` section——滚过 hero 后出现，回到上方时收回；点击 CTA 触发默认 main-product 的 `<form action="/cart/add">` 提交。
- **buy box 复用默认 `main-product`**：未自建 buybox section（per Coulson 决定，避开 #pdp__form 多选项坑）。Variant picker `picker_type: color`（Color 走 swatch，第二选项 Battery 走 button）。
- **FAQ 复用 `sections/faq.liquid`**：5 条问题 block（组装 / 电池充电 / 14 天试用 / Street legal / 2 年保修）。
- **Reviews 复用 Judge.me 插件**：`apps` 块挂 `shopify://apps/judge-me-reviews/blocks/review_widget/...`，不建独立 mf35-stitch-reviews。
- **字体加载**：`layout/theme.liquid` line ~235 Google Fonts URL 上**追加** `Oswald:wght@500;600;700` + `Space+Grotesk:wght@400;500;600;700`（原有 Big Shoulders Display / Inter Tight 不动**——mf25 / 默认产品继续用旧字体）。mf35-stitch-styles.snippet 内部 `.mf35-root` 局部覆盖 `--font-display` / `--font-body` token 切到 Oswald / Space Grotesk。
- **共享 CSS**：`snippets/mf35-stitch-styles.liquid`（唯一源，含全部 `.mf35-*` 样式 + `.mf35-root` token scoped 覆盖）。**所有 mf35-stitch section 顶部 `{% render 'mf35-stitch-styles' %}`**，无任何内联 copy（吸取 mf25-stitch-performance + swoope 的教训）。
- **类名前缀**：所有 class 用 `.mf35-*`（区别于 mf25 的 `.mf25-*` + swoope 的 `.sw-*`），三家族样式互不污染。
- **Sticky buy CTA 触发逻辑**：默认 main-product form action 含 `/cart/add`，sticky CTA 直接 `form.querySelector('button[name="add"]').click()` 触发——继承 Shopify 的 AJAX 加购 + cart drawer renderContents（参见 `assets/product-form.js` + `snippets/cart-drawer.liquid`）。

### 5.3 header nav badge 约定（admin 操作，无需碰 theme editor）

- **目的**：让 admin 在 Shopify `Online Store > Navigation > Main menu` 给任意 menu 项的 link.title 加 `[NEW]` `[SALE]` `[SOON]` `[HOT]` 等标记，前端自动渲染右上角黄底黑字 chip。
- **用法**：admin 在 Navigation 改 link.title 为 `"MF-25 Electric Bike [NEW]"` → 前端 = `MF-25 Electric Bike` + 右上角黄底 `NEW` chip。**无需碰 theme editor**。
- **实现**：`snippets/nav-item-label.liquid` 接 `title`（raw title）+ optional `class_prefix`（默认 `nav`，mobile menu 用 `mobile-menu`）。解析 `[xxx]` 内嵌语法，剥出 badge + 渲染 clean title + chip。
- **`sections/header.liquid`** 在 4 处调用（桌面 nav 父级 has-sub、桌面 no-sub、mobile summary、mobile 单 link），统一走 snippet。
- **section setting 新增**: `enable_badge_labels`（checkbox, default true）—— 一键关闭整套 badge 渲染。
- **CSS**：纯 inline（写在 section 顶部 `<style>` 块），`.nav__badge` `.mobile-menu__badge` 类；不动 `maxfoot-components.css` / `maxfoot-responsive.css`。
- **限制**：一个标题只剥**第一个** `[xxx]`（多个方括号会忽略第二个）；bracket 内必须非空 + 含字符（`[]` 自身被忽略）。

### 5.4 bf-家族（黑五活动页，2026-11 新增）

> ⚠️ **已不再挂模板**：黑五页在 2026-12 被改成圣诞页（见 §5.6）。这 4 个 `bf-*` section 仍在主题编辑器里可用，但**当前没有模板引用**。

- **背景**：参考 `mooncool.com/pages/black-friday` 做的**精简营销版**落地页。首页 hero 早已在跑 "BLACK FRIDAY 2026 EARLY ACCESS"（$1100 OFF MF-25 / $900 OFF MF-30），这次补一个专属会场页。模板 `templates/page.black-friday.json`，admin 建 handle = `black-friday` 的 page 即自动套用。
- **2 个 section + 1 共享样式 snippet**：
  - `bf-hero`：黑五主视觉（桌面/移动双图 + eyebrow 胶章 + 巨字标题 + 黄下划线 + 副标题 + badge + **全期结束倒计时** + 发光 CTA）。倒计时 4 格 DAYS/HRS/MIN/SEC。
  - `bf-offers`：双档 offer 卡（block 驱动，max 4，presets 预填 2 块：48h 闪促 / 全期）。暗底卡片 + 黄边 + kicker + value chip + 日期行 + CTA。**桌面端文案贴顶、按钮贴底**（`.bf-offer__body` 改 flex 列，按钮 `margin-top:auto` 压底，scrim 重画成「上暗→中透→底暗」），中间整段留给图里的车；**移动端（≤990px）保持文案在底部**。
  - `bf-ticker`：黄底黑字 marquee 滚动促销条（每 section 顶部 `{% render 'bf-styles' %}`，同 swoope 家族做法）。
  - `snippets/bf-styles.liquid` 是唯一 CSS 源。**照抄 `mf35-stitch-styles` 的隔离模式**（`.bf-root` + `--bf-*` token + `.bf-` 前缀）；**不要**抄 mf25 那份——它写全局 `:root` / `*{margin:0}` 会污染全站。
- **视觉方向 = 全黑金质感**：`#0E0E0E` 近黑底 + `#FFC000` 金色唯一亮色 + 颗粒噪点（SVG feTurbulence data URI）+ 黄色辉光（CTA / 倒计时数字 / 卡片边框）。**整页无白底段**。
- **暗底标题必须显式上色**：`maxfoot-base.css` 的 `h1..h6{color:var(--color-primary)}` 会压过继承的白色 → 暗底标题变黑。照主题既有写法用 `.bf-hero h1,.bf-hero h2,...{color:#fff}` 覆盖（README §15.28）。
- **促销机制 = 直接降价，前端零折扣逻辑**：在 admin 给商品设 `compare_at_price`（原价），`snippets/product-card.liquid` 自动输出「划线原价 + `Save $X OFF` + `SALE` badge」。BF 上架的 MF-25 / MF-30 / MF-33 / MF-35 线上**已经都设好原价**（$1100 / $900 / $600 / $500 OFF）。
- **其余 4 段复用现有 section**，并给它们补了暗色能力（原本 `bg` 设置是死的，schema 里有、liquid 不读）：`featured-collection`（bg 接上 white/soft/**dark** + scoped 暗色 product-card 样式）、`cta-strip`（bg 接上 yellow/**black**）、`faq.liquid`（**新增** bg 设置 light/**dark**）。三者默认值都保持原样，**首页零影响**。
- **倒计时实现**：`ends_at` 是 **text** 设置（Shopify schema **没有** `date` 类型！），格式 ISO 8601 带时区偏移 `2026-11-30T23:59:59-08:00`；JS 用 `Date.parse()` 得到绝对时刻，无时区歧义。三条降级路径都实现了：正常走秒 / **已过期** → 隐藏格子显示 `ended_text` / **解析失败** → 整个倒计时隐藏。
- **移动端 hero 布局（≤749px）**：文案贴顶（`justify-content:flex-start`）、倒计时 `position:absolute; bottom:22px` 压在图底部暗色倒影上、中间整段留给图里的车。hero 高度 `max(92svh, 680px)`；scrim 移动端重画（顶部近全黑 → 车区几乎透明 → 底部再压暗）。**桌面不变**（仍底部左对齐、倒计时在流内）。⚠️ 净空是按当前移动端图调的，**换图要重新核对**（README §10.8）。
- **推荐 banner 尺寸**：hero 桌面 **2560×1070**（2.4:1，车中右 + 左侧 40% 黑）/ hero 移动 **1080×2160**（1:2，车在 43%-70% 带，上下留黑）/ offer 卡桌面 1200×850 / 移动 750×800。写在各 section 的 image 字段 `info` 里。移动端 1:2 = hero 盒子实测比例 0.49-0.55 → 横向几乎零裁切。
- **hero 无按钮**：模板里 hero 的 `button_text` 留空，页面靠底部 `cta-strip` + 两张 offer 卡转化；section 的按钮设置保留。
- **⚠️ admin 改的图会被 GitHub 整合覆盖**：theme editor 存的就是 `templates/page.black-friday.json` 本身，整合会用 main 分支版本覆盖它 → **每次改这个模板都要把 admin 里设的图 handle 一起写回仓库**（当前：桌面 `Electric_Bikes_in_Golden_Studio_Light.png` + 移动 `pageM.png` 1080×2160），否则会被清空（README §15.29）。
- **文案硬编码英文**（同 mf25 / mf35 / swoope 三个家族）——活动页生命周期短、US 单语市场；其他 30 种语言不翻译。
- **类名前缀** `.bf-*`（第四个家族，与 `.mf25-*` / `.mf35-*` / `.sw-*` 互不污染）。

### 5.5 商品描述生成器（智能体销售渠道，2026-11 新增）

- **背景**：用户开通了 Shopify **智能体销售渠道**（agentic sales channel），AI 购物助手直接读商品目录里的 product description。主题的 PDP 视觉层**不进目录** → 规格/价格/尺寸/保修这些决策信息必须写进商品描述字段。
- **位置**：`mf-product-descriptions/`（README §16.3 有完整说明）。
- **架构**：`content.py`（手写编辑层：lede / highlights / 适合谁）+ `build.py`（**从 `templates/product.mf-*.json` 抽事实** + 从 Admin API 抽价格/库存/图片/评分 → 生成 HTML）+ `check.py` + `push.py`。
- **关键约定**：
  - **事实来自 template，编辑层来自 content.py** —— 不要手抄规格，文案改了自动跟。
  - **⚠️ 描述里不写价格、不写库存**。价格 / compare_at / 库存是 Shopify 的目录字段，会变；描述里写死一份，AI 抓到的可能跟目录真值打架。**只从目录读**。
    - JSON-LD **不发 `offers` 块**（`price` / `priceCurrency` / `availability` / `priceValidUntil` 全不发）。
    - MF-30 买盒促销条（带 $1699 / Save $900）不进描述；MF-35 对比表价格行改成无数值的相对表述。
    - `check.py` / `push.py` 有守卫：发布体里出现 `$数字` / "In stock" / "Save $" / 带数字的 `<th>Price</th>` / JSON-LD `offers` → 报错。
  - 输出是 **`body_html` fragment**（不带 doctype/html/head/body）。Shopify 存时会**解码 HTML 实体并重新序列化标记** → **禁止字节比对**，要比"可见文本 + 标签序列"。
  - **走 Admin API 推送**，不要用 admin 富文本编辑器（剥 `<style>` / `<script>`，JSON-LD 全丢）。
  - **`aggregateRating` 只在真有评论时发**：MF-35 = 0 条 → 不发；MF-30 = 166 条 @4.88 → 发。`custom.badge_1` / `keyword_2` / `keyword_3` 是主题的 SEO 关键词，已揉进 description。
  - **每个颜色是独立商品**（独立 handle + 独立 product），所以每个 SKU 一份 HTML。
- **已覆盖**：MF-35（Brooklyn Gray）、MF-30（5 色）、MF-33（2 色）、MF-31（2 色）、MF-32（2 色）= 12 个 SKU。
- **注意**：商品描述**不会渲染在 PDP 上** —— `main-product.liquid` 的 schema 有 `description` block 但 liquid 里没渲染，且各模板也没挂。所以它是纯目录数据（正好是 agentic channel 要的）。要让人也看到得改主题。
- **加新商品**：在 `build.py` 的 `PRODUCTS` 表加一行（product id → 家族 + 颜色 slug），在 `content.py` 加家族编辑层（MF-32 就是抄 MF-31 改轮径），然后 `build.py` → `check.py` → `push.py`。

### 5.6 xmas-家族（圣诞活动页，2026-12 新增）

- **背景**：把黑五页改成圣诞页。视觉方向 = **深绿 + 正红 + 暖金**，跟 bf- 的黑金完全是两套皮肤。**两个模板内容相同**：`templates/page.black-friday.json`（线上已有的 handle，URL 还是 /pages/black-friday）+ `templates/page.christmas.json`（干净 URL 用），都指向同一套 xmas- section，删掉任一个都不影响另一个。
- **配色从效果图上量的**（不是猜的）：底 `#0E281B`、面板 `#133A25`、红 `#C0392B`（按钮/徽章）/ `#9F262B`（ticker 条）、金 `#EDCD24`、产品卡 `#FFFFFF`。
- **3 个 section + 1 共享样式 snippet**：
  - `xmas-hero`：绿底 hero（桌面图 `GG.png` / 移动图 `G_994d807e…png`）+ 红胶章 + 金 kicker + 巨白标题 + **红框倒计时面板**（❄ 雪flake + 金色数字 DAYS/HRS/MIN/SEC）。hero **没有 CTA 按钮**（跟 bf 版不同）。
  - `xmas-ticker`：红底黑字 marquee 促销条（黄描边 + 金色分隔点）。
  - `xmas-offers`：两张 offer 卡（桌面 1200×850 / 移动 750×800），文案在上、按钮贴底，中间留给图里的车。
  - `snippets/xmas-styles.liquid` 唯一 CSS 源，`.xmas-root` + `--xmas-*` token 隔离，**第五个家族**，与 `.bf-*` / `.mf25-*` / `.mf35-*` / `.sw-*` 互不污染。
- **移动端 hero 的关键取舍**：移动端那张 1:2 竖图里，**车在画面 21%-40%**，灯串在 0-15%。所以「文案贴顶 + 车不被挡」做不到两全 —— 实测解法是**把媒体锚到 hero 下半部**（`.xmas-hero__media{top:50%}`）+ 顶部 90px 渐变过渡，代价是**灯串被裁掉**。要同时留住灯串，**必须重裁一版移动端图**（车放到 55%-80%）。
- **倒计时**：`ends_at` 是 **text** 设置（Shopify schema **没有** `date` 类型），ISO 8601 带时区偏移；JS 用 `Date.parse()`。三条降级路径同 bf 版（正常 / 已过期 → 显 `ended_text` / 解析失败 → 整块隐藏）。
- **复用段 + 圣诞配色**（都加了 `christmas` 选项，**默认值 = 原样，首页零影响**）：
  - `featured-collection.liquid` → `bg: christmas`（绿底 + **白卡** + 红 HOLIDAY DEAL 徽章 + **金蝴蝶结**（CSS `::after` + 内联 SVG）+ 金规格值 + 红价格 + 红按钮）。另加 `badge_label` 设置 → 传给 `snippets/product-card.liquid` 的新参数（**没传就还是原来的 SALE / % OFF**）。
  - `faq.liquid` → `bg: christmas`（绿底 + `#133A25` 卡 + 金 ❯ 图标）
  - `cta-strip.liquid` → `bg: christmas`（绿底 + 金顶边 + 红按钮）
  - `newsletter.liquid` → 新增 `bg` 设置（dark / christmas）→ 绿底 + 金标题 + 红按钮
- **类名前缀** `.xmas-*`；文案硬编码英文（同其他家族）。

### 5.7 AEO / JSON-LD 结构化数据（2026-12 新增）

- **三块 JSON-LD 都在 `layout/theme.liquid` 的 `</head>` 前**（约 365-410 行），不是 Dawn 那种放在 `sections/header.liquid`：
  1. `Organization` —— 品牌实体。`contactPoint.telephone` 曾是占位符 `+1-XXX-XXX-XXXX`，已改成真实客服号 `+1-818-305-6122` + `support@maxfoot.bike` + 营业时间（周一至周五 10:00-17:30 PST、周六 10:00-16:30 PST）。`logo` 原来写死 `https://maxfoot.bike/logo.png`（**404**），改成 `settings.logo` 有值时取主题 logo，否则回落 `/cdn/shop/files/3209422033800015270.png`
  2. `BreadcrumbList` —— 目前**只有 Home 一级**（全站硬编码），产品页/文章页的层级还没做
  3. `Product` —— **新增**，`{%- if request.page_type == 'product' -%}{%- render 'product-jsonld' -%}{%- endif -%}`
- **`snippets/product-jsonld.liquid`（新增 snippet）**：按变体数分两种形态（schema.org 里 ProductGroup 是 Product 的子类，共用大部分字段）：
  - **单变体商品（72 个）** → `"Product"` + 一个 `offers`
  - **多变体商品（35 个，主力车型几乎都在这）** → `"ProductGroup"` + `hasVariant` 数组，每个变体一个 Product + 自己的 offers（评分/退换政策/电池参数都保留；**不要退回官方 `{{ product | structured_data }}`，那个只有 name/brand/image/offers，评分和退换政策会丢**）
  - 两种形态共用：name / description / url / productID / image / brand / category / productCategory / aggregateRating / additionalProperty / hasMerchantReturnPolicy
- **为什么产品页原本没有 Product schema**：Dawn 只在 `sections/featured-product.liquid` 里输出 `{{ product | structured_data }}`，**产品页模板本来就没有**。所以 AI 引擎读产品页拿不到任何结构化价格/库存/评分。
- **坑 1 —— judge.me 评分是「型号家族级」**：同家族不同颜色商品（MF-25 蓝/绿/灰是三个独立 Product）拿到同一份评论数与均分，每页都输出 `aggregateRating` 有被判重复评论标记的风险 → snippet 顶部 `mf_rating_enabled` 可一键关掉。
- **坑 2 —— schema 价格不能用 `money_without_currency`**：它按店铺货币格式输出，逗号小数位地区会产出非法价格值（Shopify 官方文档点名）。正确写法 `product.price | divided_by: 100.0 | round: 2`。
- **坑 3 —— `mainEntityOfPage` 别用 `request.origin | append: page.url`**：文章页 `page.url` 是 `/`，拼出来是首页地址。`sections/main-article.liquid` 的 Article JSON-LD 已改成 `{{ canonical_url | json }}` 并补了 `dateModified`。
- **坑 4 —— `product_type` 判整车要写三种**：全店整车类型是 `Electric Bike` / `Electric Tricycle For Adults` / `Electric Tricycle For 2 Adults` / `Fat Tire Electric Trikes For Adults` / `Folding Electric Tricycle For Adult`。**`Tricycle` 里没有 `Trike` 子串**，只判 `Bike`/`Trike` 会漏掉 9 个三轮车商品（退换政策不输出）。
- **没有输出 `shippingDetails`**：店铺只公示了「48 州免运费、1-2 个工作日发货」，没有运输时效区间；Google 要求填 `transitTime`，乱填会被判商家商品信息不准确。政策确定后再补。
- **改 schema 后**：Shopify admin 里旧 section instance 仍引用旧字段 → 需用户 reset / 删了重加。

## 6. README 导航速查（深度文档入口）

| 想查 | README § |
|---|---|
| 全项目结构 / 三目录边界 | §2 |
| 品牌视觉 DNA / 调性 | §3 |
| 设计 tokens（颜色/字体/按钮） | §4（tokens 在 `layout/theme.liquid` ~239-254） |
| 跟 Coulson 配合的沟通铁律 | §5 |
| commit 格式 / 命名 / section 模板 | §6 |
| Liquid 规范 / 媒体 / schema 坑 | §7 |
| CSS 架构 / 通用模式 / 断点 | §8 |
| JS 规范 / maxfoot.js 模块地图 | §9 |
| 90+ section 全库 | §10 |
| 25+ 模板 | §11 |
| product card / metafields | §12 |
| header/footer/cart 全局组件 | §13 |
| App 集成（Impact-cart/Judge.me/Pagefly） | §14 |
| 20+ 踩坑清单 | §15 |
| 验证工具 / git 操作 | §16 |
| 常见任务模板 | §17 |
| troubleshooting | §18 |
| 用户设计偏好 | §19 |

## 7. 沟通偏好（跟 Coulson）

- 白话 + 实物（commit hash / 截图），拒绝空话与长 explanation；重要决策给 A/B/C 让他拍板。
- 数据说话不记忆说话；用户截图打脸先验证再认错。
- 详见 README §5.1 / §19。
