---
name: muan-workbench
description: 木案·个人工作台（单文件 PWA，双端：电脑本地服务 + 手机云托管）的维护手册与验证流程。当用户要求修改/审查/部署「木案」「个人工作台」「muan」应用，或处理该项目的手机端/电脑端适配、AI 对话通道、Supabase 云同步、PWA 图标、底部导航、桌面组件（Electron 第二窗口/桌面挂件/常驻桌面看板/待办课程热点小报）、发布上线时使用。含双端架构地图、CRLF 安全编辑、data-action 白名单审计、手机/桌面视口回归、Electron 透明窗口定位（workAreaSize vs size）与 CloudStudio 部署五步验证法，以及数据与隐私安全红线。
agent_created: true
---

# 木案 · 个人工作台维护手册（双端版）

## 0. 项目档案

- 仓库结构（本 skill 随仓库发布）：`app/` = 工作台本体源（index.html / server.js / sw.js / manifest.webmanifest / 图标），`skills/muan-workbench/` = 本 skill，`references` 在 skill 内。新用户 `git clone` 后，<repo>/app 即完整可运行本体。维护/开发的目标目录 = `<repo>/app`（日常会话中由调用方给出实际克隆位置，文档一律用 `<repo>` 占位，**发布到 GitHub 前不得写入个人真实路径**）。
- `index.html`：**单文件应用**（CSS+HTML+内联 JS，约 530KB），**CRLF 换行**。同一份代码同时服务电脑端与手机端，靠 `USE_API` 等运行期分支区分。
- `server.js`：**电脑端本地代理**（默认端口 8765）：静态页 + `/api/state` 读写本机磁盘库 `data/muan.db.json` + AI 代理（**AI Key 只在服务端**，前端永不接触）。CORS `*`，同一局域网手机可直连 `http://<局域网IP>:8765`。
- `app/` 同时充当**手机端发布目录**（manifest/sw/图标同目录）。改完源码需发布时，直接把 `app/` 推到静态托管即可（保持 index.html、sw.js、manifest.webmanifest、图标同层）。
- `sw.js`：PWA 离线壳。**每次改动本文件或 index.html 都必须把 `SW_VER`（形如 'muan-v14'）加 1**，否则手机缓存不更新。
- 图标：`icon-192/512/maskable-512.png` 真实 logo（米色底+墨绿木桌）为 PWA 桌面图标源；网页顶栏 logo 用 icon-light（米色底）data URI 内嵌，不依赖文件。
- 部署（手机端）：`app/` 已含全部静态资产（index/sw/manifest/icons），整目录即发布内容；CloudStudio 等静态托管发布 `directory=<repo>/app` → 得 `https://<id>.app.workbuddy.link`。发布管理：设置 - 数据管理 - 我发布的应用。

## 1. 双端拓扑与数据链路

```
电脑端：浏览器 → server.js(:8765) → 本机磁盘 data/muan.db.json
手机端：PWA(静态托管) → localStorage 或 Supabase(REST)
同步中枢：Supabase 数据库一行 muan_state —— 本机数据为主，云端只做端间搬运
```

- 启动时 `USE_API`（协议为 http/https 且走本机服务）→ 用 server.js；纯静态托管 → 手机端分支。
- 电脑端持久化：`save()` → `POST /api/state`（整体覆盖写）；加载 `GET /api/state` + `mergeDeep(DEFAULT_STATE(), remote)` 迁移。
- 手机端：`localStorage` 键 `muan.state`（或云 session 存在时以云为准）。
- **关键防坑**：服务端无数据时**绝不回退浏览器旧 localStorage 并写回**，否则旧缓存会把"清零"后的经验/木币/签到还原（代码内已显式处理，勿改回）。

## 2. Supabase 云同步机制（两端同步的实现）

- 表：`muan_state(id, data jsonb, rev bigint, updated_at, user_id, device)` —— **每个账号一行**（`user_id=eq.<uid>` 查询），RLS 保证只能读写自己那行。
- 鉴权：Supabase Auth（邮箱+密码 → session），纯前端 REST，`/auth/v1` 与 `/rest/v1` 请求 **Service Worker 一律直通不拦截**（见 sw.js fetch 规则）。
- 并发：**rev 乐观锁**。推送带 `rev=eq.<n>` 条件写，影响 0 行即冲突。**自动推送冲突不静默覆盖**：跳过并节流提示；只有手动「立即同步」才弹二选一（本机为准/云端为准）。
- 合并：`cloudMerge` 顶层模块 **last-write-wins**（同模块两端都改则取推送方/较新方），仍有冲突才走人工二选一。
- 关键本地存储键：`muan.cloudSession`（会话）、`muan.cloudRev`、`muan.deviceId`（设备名：'手机/电脑 '+随机串）、`muan.autoSync`。
- **手机端 AI 通道（v3）**：不走 Edge Function，用 **Supabase 数据库 RPC + pg_net**：`/rest/v1/rpc/muan_ai_ask`（payload）发起 → `muan_ai_poll`（rid）轮询结果。**LLM 密钥存数据库 Secret**，前端不填 Key。依赖 `supabase-setup-v3.sql`（建表 + RPC + 启用 pg_net）；报"未执行 v3 脚本"时提示用户到 Supabase SQL Editor 执行。
- 电脑端 AI：走本地 `server.js` 代理（Key 在服务端）。手机端在「对话」页不能也不应填 Key。

### 安全红线（本项目特殊要求）
- `index.html` 顶部 `DEFAULT_CLOUD` 里硬编码了**用户自己的 Supabase URL / publishable key**（anon 可公开但属用户环境）：skill/文档/对话里一律不写真实值；**若开源/分享，必须将两值清成 ''**（源码注释已标注"开源发布前必须清空"）。service_role/secret 任何情况下不外发。
- 用户录入的业务数据、昵称、身份、AI 密钥：封装 skill、示例、报告时一律用占位符，不出现真实内容。
- 代码内若带具体部署者的 Supabase 项目域名/凭据，仅存在于其本地克隆中；**公开文档与示例一律占位，严禁随仓库发布真实值**（仓库内 app/index.html 的 DEFAULT_CLOUD 必须为空值 + 指引注释）。

## 3. 前端架构地图

- **视图**：`VIEWS`（约 2820 行）注册 16 视图 `{label,ico,render}`：overview/time/sport/course/study/research/inspiration/reading/finance/rewards/news/review/ai/me/apps/settings（settings 保留无导航入口，render 被 me 复用）。导航 key 走 `data-view`。
- **导航**：`renderNav()` 按 `NAV_GROUPS` 渲染 `nav-item` + 尾部附加 apps 节点。
  - 手机底栏（≤768px）：CSS 白名单放行 `overview/ai/apps/me`，`order`：apps=2、me=3 → 概览|对话|更多|我的；四等分、选中圆角 16px（勿写 border-radius:0）。
  - 电脑侧栏：显示全部分组（apps 节点被 `@media(min-width:769px){#nav .nav-item[data-view="apps"]{display:none}}` 隐藏——**桌面无「更多」**，功能全部直列；概览页的 `#detail .ov-profile-strip`（个人档案条）同样桌面隐藏、手机保留。
- **图标库** `ICONS`：24 viewBox、stroke 线稿；`ico(name)` 生成。新增保持同风格。
- **事件**：`data-action` → 全局委托 `handleAction`，先进**点击白名单**（约 32 exact + 34 startsWith 前缀族）。**新增动作必须同步加白名单前缀**。输入类（set_lead/set_sit/bg_file 等）由全局 change 委托保存，modal 内同样生效。
- **弹窗**：`openModal(title,bodyHtml)`（#modalBox）。**弹窗是静态快照**：内部若有切换类动作（如背景模式），需调用 `refreshSettingsModal()`（按 h2 标题匹配 6 个设置弹窗重建 body；存储弹窗重建后自动 storeRefresh）——见 bg-mode/bg-soft/bg-rm 接入示例。
- **renderView 特判**：overview 启 hero ticker（`window._heroTimer` 防重）；settings||me 触发 storeRefresh（无 #storeBody 时 guard return）。
- **手机端服务探测**：`detectLocalServer` 必须校验 `/api/health` 返回**真实 JSON**才算本机在线——静态托管 SPA 会把不存在路径回退成首页 HTML(200)，只查 `r.ok` 会误判（历史教训）。
- **Toast 配色防坑**：通用 `.toast{...}` 若带 `!important` 会覆盖 `.toast.gold/.toast.warn` 背景 → 用 `.toast:not(.gold):not(.warn)` 收敛作用域，专属类补 `!important` + `font-weight:600`（历史翻车）。

## 4. CRLF 安全编辑（第一优先级）

index.html 为 CRLF。批量改动用 Python，铁律：

```python
raw = io.open(p,'rb').read().decode('utf-8').replace('\r\n','\n')
# ... str.replace 前先 assert raw.count(old)==1（锚点唯一，写清 tag）...
io.open(p,'wb').write(raw.replace('\n','\r\n').encode('utf-8'))
```

锚点取行内唯一片段；不在 CRLF 文件用 sed 做多行替换。

## 5. 五步验证法（每次发版走全套）

1. **语法**：取最后一个 `<script>` 段 `node --check`。
2. **覆盖审计**：提取全部 `data-action="([\w-]+)"` 字面量 vs 白名单 exact/前缀差集为空；`data-view=` ⊆ `VIEWS` keys。
3. **版本**：确认 `app/` 内 index.html / sw.js / manifest / 图标同层一致；`SW_VER` +1。
4. **部署**：CloudStudio deploy（directory=<repo>/app）。
5. **双端回归**：
   - 手机视口 390×844：底栏四 tab → 各视图真实点击（apps 页 .app-row / 我的 .set-row）断言 `#detail` 无「该页面渲染出错」、modal 开关正常；几何用 getBoundingClientRect 断言。
   - 桌面视口 1280×800：无横向溢出、侧栏无 apps、概览无 ov-profile-strip。
   - `navigate()` 等函数不在 agent-browser eval 全局作用域，须走真实 DOM 点击路径（底栏 tab / apps row / set-row）。

## 6. 移动端体验约定（用户高频调整项）

- 顶栏品牌 `.tb-brand`：无药丸框（去背景/边框/圆角/padding），logo=米色底 icon-light data URI，img `object-fit:contain` 28px。
- AI 输入行：附件/语音方形 36×36，**发送圆形 40×40**（视觉与方 36 等大、主钮突出）；外壳 compact padding、统一 gap。
- 概览个人档案条（手机显示/桌面隐藏）：昵称 + 生日**斜体小字**（未填不渲染）+ 座右铭，**无编辑按钮**（编辑在「我的」）。
- 「更多」页顶部一行 📲 安装提示（含安卓/iPhone 方法），下接分组功能条目 .app-row。
- 概览个人资料编辑统一走「我的」页（me hero ✏ 或 个人资料栏 → profileForm 弹窗）。

## 7. 用户协作习惯

- 改完必给线上地址 + 提示「手机刷新/关标签重开」；管理发布 = 设置 - 数据管理 - 我发布的应用。
- 反感堆砌功能；功能默认顺序可写死，但展示集必须来自实际数据（自由输入字段不硬编码白名单）。
- 改动前先整段读受影响 CSS/JS；锚点脚本一次性多替换、逐个打 OK 日志。

## 8. 终端用户指南（从零自部署一套「电脑 + 手机 + 双端同步」）

> 用途：用户安装了本 skill、但还没有可用实例时，agent 按此节逐步引导；或把本文件发给用户照做。references/ 内含建表 SQL（均无用户敏感信息，可随 skill 一起发布）。

### 8.0 安装本 skill（给 agent 使用者）
把整个 `muan-workbench/` 目录放入 `~/.workbuddy/skills/`（用户级）或项目 `.workbuddy/skills/`。之后在对话中说「帮我配置木案工作台 / 双端同步怎么弄」，agent 会加载本手册并照 §8 引导。

### 8.1 电脑端安装（Windows / macOS / Linux）—— 详细分步
给用户逐步照做；出现任何一步失败先按 §9/FAQ 排查：
1. **拿代码**：`git clone <仓库>` 或 GitHub `Code → Download ZIP` 解压。
2. **装 Node.js（一次性）**：Windows 到 nodejs.org 下载 LTS .msi 安装；macOS `brew install node`；Linux 用系统包管理器。验证：终端 `node -v` 输出 v18+。
3. **一键启动**：
   - Windows：双击仓库根 `start-muan.bat`（黑窗口**不能关**；2 秒后自动开浏览器；控制台打印 `MUAN_LISTENING=端口`，8765 被占会自动递增）。
   - macOS/Linux：`chmod +x start-muan.sh && ./start-muan.sh`。
4. **验证**：浏览器打开 `http://localhost:8765/`，见「木案 · 个人工作台」并能新增数据即成功（数据存 `app/data/muan.db.json`）。
5. **（可选）电脑端也装成桌面应用**：Chrome/Edge 打开 localhost 页面 → 地址栏「安装」图标或菜单 ⋮ →「安装 木案」→ 桌面/开始菜单出图标，无地址栏窗口（仍需先启动服务）。
6. 局域网应急：同 WiFi 手机访问 `http://<电脑局域网IP>:8765`（临时；正式请走 §8.3 云同步 + §8.2 PWA）。

#### 8.1.1 预置背景图（4 张，开箱即用）
工作台内置 4 张主题背景图（用于「我的 → 外观设置 → 主题氛围」），已随仓库一起发布在 `app/data/`：
- `data/forest-hero.jpg`（默认 · 林间晨光）
- `data/bg-blue.png`（蓝调）
- `data/bg-ochre.png`（赭石）
- `data/bg-violet.png`（紫调）

**首次 clone 后若发现背景图缺失**，原因多为 `.gitignore`/`.zip` 过滤了 `app/data/` 下的图片；处理方法：
1. 确认这 4 个文件存在于 `app/data/`（不是被 `.gitignore` 排除或被 zip 漏打包）。
2. 若确实缺，从仓库重新拉取（`git pull`）或解压完整 zip；不要把它们移到别处，否则 `data/<file>` 的相对路径会失效。
3. `server.js` 把 `app/data/` 作为静态目录暴露，前端 CSS 直接以 `data/forest-hero.jpg` 等相对路径引用，**别改成绝对路径或外链**。

用户在「我的 → 外观设置」上传的自定义背景存 `app/data/muan.db.json`（base64 内嵌字段），与上面 4 张预置图互不干扰。

### 8.2 手机端安装（PWA）—— 详细分步
前置：把仓库 `app/` 目录**整体**发布到任意 HTTPS 静态托管（CloudStudio / Netlify Drop / GitHub Pages 均可；app/ 已含离线壳全部文件，无需构建）。
1. **iPhone / iPad（必须用 Safari）**：打开线上地址 → 底部「分享」（方框+↑）→「添加到主屏幕」→ 确认「木案」→ 右上「添加」。完成后桌面图标即全屏 App。
2. **Android**：Chrome 右上 ⋮ →「安装应用」/「添加到主屏幕」；Edge 右上 ⋯ →「添加到手机 → 安装应用」；地址栏若出现 ⊕/「安装」图标可直点。完成后桌面图标全屏运行。
3. **验证**：桌面图标名「木案」、打开无地址栏、断网可开已缓存页、顶栏为米色药丸+墨绿木桌图标。
4. 提示文案：网页内「更多」页顶部有安装方法一行；iPhone 装完从桌面进入即独立 App。

### 8.3 双端同步（Supabase）—— 每台设备都要做的四步
1. **建项目**：supabase.com 免费注册 → 新建项目。
2. **执行 SQL**（一次即可）：Supabase 控制台 → SQL Editor → 依次执行 `references/` 里的脚本：
   - `supabase-setup.sql` —— 建 `muan_state` 同步表 + RLS（**必须**）
   - `supabase-setup-v3.sql` —— 手机端 AI 通道（可选）：先到 Database → Extensions 启用 `pg_net`，再执行；执行前把脚本头部 DeepSeek API Key 占位符换成你自己的
   - `supabase-setup-v2.sql` 为历史版本，**无需执行**
3. **填凭据**：应用内「我的 → 数据与同步」→ 展开「☁️ 自建后端配置」→ 粘贴 **Project URL** 与 **Publishable(anon) Key** → 保存 → 测试连接。
   - 获取位置：Supabase 项目 → 顶部 Connect / Project Settings → API。anon 可公开给前端；**service_role 绝不填、不外发**。
4. **登录同账号**：注册（邮箱+密码）→ 电脑与手机登录**同一个账号** → 保持「自动同步」开启。之后任意一端改动约 3 秒自动推送合并。

**冲突与回退**：两端同时改了同一模块 → 自动推送不静默覆盖（只提示）；手动「立即同步」时可选「本机为准 / 云端为准」；历史版本可在「🕘 云端备份」中回退。

### 8.4 常见报错速查
- 手机「对话」提示未执行 v3 / 需先配置 → 执行 `supabase-setup-v3.sql` 并填入 DeepSeek Key；且需已登录云账号。
- 云同步收不到确认邮件 / 登录被拒 → 打开注册确认链接；或到 Supabase Authentication 关闭 Email 确认后重试。
- 手机 AI 报网络错误 → 确认打开的是 **HTTPS 线上地址**（本地 `http://局域网IP` 时 AI 会走错分支）。
- 忘凭据从哪来 → 「数据与同步」卡内的说明与「复制建表 SQL」按钮即可复现。
## 9. 数据抓取链路与恢复指南（时事热点 / 学术文献）

用户安装后可用的抓取能力按「跑在哪一端」分三层——排查与引导都先看这一节。

### 9.1 手机端（静态托管，无 server）也能直连的源
- **时事热点 · 微博 / 抖音 / 知乎**：前端 `HOT_DIRECT` 直连公开聚合源 `https://60s.viki.moe/v2/{weibo,douyin,zhihu}`；代码逻辑：先试本机 `/api/hot`，连不上自动回落直连，因此**无需任何后端即可工作**。
- **学术文献 · OpenAlex / Crossref**：浏览器直连 `https://api.openalex.org/works|sources...`、`https://api.crossref.org/journals/<issn>/works...`（CORS 开放）。用于文献库检索/期刊检索/知识补充，手机可用。

### 9.2 依赖电脑端 server.js 的源（装机后“没抓到”先查这条）
- **时事热点 · 学术前沿、小红书**：仅 `node server.js` 的 `/api/hot` 提供（多平台多源抓取 + 5 分钟缓存；GET `/api/hot?refresh=1` 强刷、POST `/api/hot` 指定 sources）。UI 空态文案已明示“学术前沿/小红书需本机电脑端”。
- **文献雷达 · 期刊最新文章**：前端请求写死 `http://localhost:8765/api/journals?action=latest...`，**只有本机浏览器**能拉（手机/远程不可用，属现状边界非 bug）。

### 9.3 「抓取失效」排查清单（按序）
1. 电脑端打开页面→热点页：三个标签（微博/抖音/知乎）是否有数据？→ 有＝server 或直连正常；无＝网络到 `60s.viki.moe` 不通或源失效（换网络/过会儿重试）。
2. 学术前沿/小红书空：确认 `node server.js` 在跑、浏览器开的是 `localhost:8765`（不是 file://）；server 日志看抓取错误。
3. 文献雷达空：同样先确认 server 在跑；再在设置页「存储与清理」看路径（/api/store 返回 logs）；必要时看 `muan.log`。
4. 手机端：只用微博/抖音/知乎 + 学术库检索；学术前沿/小红书/雷达请在电脑端用——这是设计边界，不当作故障。

### 9.4 若未来要让手机端全量抓取（可选方向，默认不做）
把 `/api/hot`、`/api/journals` 移植为 Supabase 数据库函数（参照 v3 AI 通道的 RPC + pg_net 模式）或独立代理服务；同时把 1998 行写死的 `localhost:8765` 改为相对/可配置基址。**注意用户偏好克制**：热点平台保持原 5 个（学术前沿/微博/抖音/知乎/小红书），只做可靠性增强，不扩平台。

## 10. 科研进程 · 文献精读（2026-09-23 增，对齐飞书多维表格）

来源：用户希望把飞书「新闻传播学科研文献阅读与管理系统」的字段/视图/功能复刻进科研进程。
复刻范围 = **字段与视图结构 + 功能与规则**（不导入数据行）。

### 10.1 数据结构（`state.research.papers[]` 新增）
| 字段 | 说明 |
|---|---|
| `abstract` / `findings` / `method` / `theory` / `gap` / `future` | **六维**，对应飞书的 6 个「AI 生成」列 |
| `theoryTags` | 数组，理论视角标签（与 `tags` 分类标签是**两套独立体系**） |
| `srcName` | 原始文件名（手机端导入不落文件时，靠它说明来历） |
| `aiMeta` | `{at, chars, pages, truncated}` —— 上次解读的时间与依据，界面会显示 |

所有渲染点必须 `||''` 兜底。**记录编号、创建人字段按用户意愿未做**（本地单人应用无意义）。

### 10.2 视图（`LIT_VIEWS`，对齐飞书 5 个预设视图）
全部文献 / 理论视角（`theoryTags` 非空 **或** `theory` 有实质内容）/ 媒介研究（`tags` 含「媒介研究」）/ 在读（`status==='在读'`）/ 引用格式库。
与「状态」筛选并成**两行 chip**（两个概念，别混成一行）。chip 生成统一走 `litViewChipsHtml()`——
**引用格式库视图也必须渲染视图条**，否则用户进去出不来（踩过）。

### 10.3 引用格式
`apaCite(p)` 按 APA 7 拼「作者 (年份). 标题. 来源.」，自动、不手填。
**占位语必须清洗**：模型爱回「原文未涉及」，六维里保留它是有用信息，但题录字段
（title/author/venue）不清掉就会拼出「原文未涉及 (2022). 标题. …」这种垃圾引文。
判定走 `litPlaceholder()`；`normalizeLitObj()` 里统一处理。`theoryTags` 解析要**先 trim 再剥引号**。

### 10.4 PDF 正文抽取（浏览器端，不是服务端）
`vendor/pdfjs/`（pdfjs-dist 4.0.379 legacy，360KB + 1.08MB）。
**必须走浏览器端**：手机端是静态托管、没有 server.js，只有浏览器端双端通用。
- 新增静态资源类型要同步补 `server.js` 的 MIME 表，否则 dynamic `import('*.mjs')` 被当 octet-stream 拒绝
- 抽不到正文 / 扫描版 PDF → **明确报错并引导「粘贴正文」**，绝不让模型凭标题猜
- Node 端跑 pdf.js 需要 DOMMatrix/Path2D 垫片，别拿它当验证手段，直接用浏览器验

### 10.5 AI 解读可靠性（四道闸，缺一不可）
`litAnalyzeCore(text, base)`：
1. **低温** `temperature: 0.2`（`aiCall(messages, noTools, opts)` 第三参，server.js 透传）
2. **JSON 解析失败自动重试一次**，并附「只输出 JSON」的提醒
3. **归一化 + 校验**：`normalizeLitObj()` 规范字段；**有效维度 < 4 项判为失败，不落库**
4. **依据可追溯**：写 `aiMeta{at, chars, pages, truncated}`，界面显示「上次解读 … · 依据正文 N 字」
一次调用同时产出**题录 + 六维**（省一半调用量）；题录只补空、不覆盖用户手填。

### 10.6 批量导入（拖放弹窗）
入口两处：AI 对话页输入行 📚 + 空态 chip；文献库标题「导入 PDF」。
`litImportModal()` 弹窗含**虚线拖放区**（示意拖入位置）+ 选择文件（multiple）+ 逐条状态列表 +
「同时做 AI 六维解读」开关。流程：上传到 `data/media/` → pdf.js 抽正文 → 一次 AI 调用 → 落库。
- 拖放区要 `addEventListener` 绑 `dragenter/dragover/dragleave/drop`（不是 data-action，拖拽不走点击委托）
- 手机端没有 `/api/media`：**能解读但不落文件**，`file=''` + 记 `srcName`，界面标「无原件」并提前告知

### 10.7 阅读与管理
- 内嵌 PDF 阅读器 `litRead()`：pdf.js 渲 canvas + 翻页 / 缩放 / 新标签兜底
- 展开区有**阅读状态快捷切换**（待读/在读/精读中/已读/已引用），标「已读」自动补进度 100%
- 删除走已有 `delColl`，但提示语要说明**附件不会一起删**，之后可在设置里用「无引用附件」清理

### 10.8 全局 AI 与科研 AI 互通
**同一条对话**：科研面板不再有独立 `resAiMsgs` / `RES_AI_SYSTEM` / `buildResContext`。
- 共用 `chatMessages` + `aiSessId` + `AI_TOOLS` + `buildAiContext()`
- `buildAiContext()` 里并入 `litContextBlock()`（文献库明细 + 研究问题 / 里程碑 / 在途稿件）
- **`aiRender()` 末尾必须调 `resAiRender()`**：原来 `#aiMsgs` 不存在就 `return`，
  导致在科研页发消息时面板不刷新
- 科研面板发送走 `resAiSend()`（复用 `aiRun()`），不另写一套

### 10.9 设置里的文献存储
「我的 → 存储与清理」新增「📚 科研文献附件」一行：文献数 / 有原件数 + 「打开附件目录」。
`server.js` 新增 `POST /api/open-folder {which}`，**只放行 media / data / backups 三个目录**
（白名单在服务端再校验一次，实测 `../../Windows` 被拒），Windows 走 `explorer`、macOS `open`、Linux `xdg-open`。

### 10.10 本次踩坑（务必记住）
1. **`data-action` 点击白名单是硬编码前缀匹配**。本次新增动作必须同时补前缀
   （已加 `lit-` `res-ai` `imp-` `pdf-`），否则点击**静默失效、零报错**。
2. **同名注释会坑正则**：CSS 里有一条 `/* ===== 文献精读（对齐飞书…`，JS 里也有一条。
   用正则整段替换时锚点必须带够区分度（JS 那条含「的字段与视图」），否则会从 CSS 一路吞到 JS。
3. **`aiCfgOk` 只在访问过「对话」页后才赋值** → 非 AI 页要用模型前先 `await ensureAiCfg()`。
4. 验证手段：白名单覆盖**不要手敲前缀列表**（必漏），要从源码抽出那串条件表达式
   `new vm.Script('(a)=>('+expr+')').runInNewContext({})` 编译成判定函数再逐条验。

### 10.11 布局与多选（2026-09-23 二版）
用户反馈「内嵌 AI 面板把列表挤窄、长回答没地方看」「文献要能多选管理」，据此调整：

- **AI 改弹窗式**：科研页只留一条细入口 `resAiBarHtml()`（状态点 + 打开对话 + 导入文献），
  点「打开对话」才 `resAiModal()` 开弹窗。弹窗容器仍是 `#resAiBox`，所以 `aiRender()` 里的
  `resAiRender()` 不用改；另加 `resAiBarRender()` 让入口条反映「正在回答…」。
  `aiStartNew()` 不关弹窗（`res-ai-new`）；`res-ai-goto` 必须 **先 `closeModal()` 再 `navigate('ai')`**，否则弹窗盖在新页面上。
- **筛选可收起**：视图/状态两行 chip 默认折叠，只留一行摘要「全部文献 · 全部状态 · 命中 N 篇 展开▾」，
  省下两行竖向空间给列表。状态存在 `litFilterOpen`。
- **多选批量管理**：`litSelOn` / `litSel`（id 数组）/ `litVisibleIds`（当前筛选结果，供「全选本页」）。
  进入多选后行首出勾选框、整行点击即勾选、**隐藏单条删除键**（防误删）、自动收起已展开项。
  工具条 `litSelBarHtml()` 批量动作：全选本页 / 清空 / 改状态 / 加标签 / 复制引文 / 删除。
  改状态与加标签走小弹窗（避免在 change 监听里加分支）；删除走 `askConfirm`。
  **`askConfirm(title, msgHtml, onYes)` 只有 3 个参数** —— 多传一个按钮文案会把回调顶掉，删除静默失效（踩过）。
- **阅读排版**：详情里「操作按钮」提到六维之前（看完就能操作），六维单独包在 `.lit-read` 里
  （字号 13.5、行高 1.85、桌面两栏），元信息（状态/标签/笔记/引文/原件）收进 `.lit-metabox`。
  列表摘要用 `-webkit-line-clamp:2` 截两行。
  **别用 `max-width:46ch` 限制中文行宽** —— `ch` 按数字 0 的宽度算，中文下 46ch 只有约 23 字/行，太窄；栏宽本身（约 480px ≈ 35 字）就合适。
- 列表里「已精读」与「六维 6/6」**只留一个**（重复说同一件事很吵）：满 6 维显示「已精读」标签，部分完成才显示「六维 N/6」。
- 分类标签与理论视角标签**合成一行**显示，不要因为有了理论标签就隐藏分类标签（那是「媒介研究」视图的依据）。

### 10.12 全文读取：分段全读（不再截断）
**问题（用户实测反馈）**：4 篇真实文献里有 1 篇标了 truncated、1 篇只抽出 2013 字。
用「逐页字数」诊断后定位到**两个不同原因**，别混为一谈：

| 现象 | 真实原因 | 处置 |
|---|---|---|
| 22808 字却标 truncated | **旧版 `LIT_TEXT_MAX=20000` 硬截断**，长文尾部（往往是结论/局限）根本没送模型 | 改成**分段全读** |
| 3 页只抽出 2013 字 | 第 1、3 页**没有文字层**（扫描/图片页）——PDF 物理限制 | **精确报出缺哪几页** + 提供合并粘贴 |

- `LIT_CHUNK=14000` 字/段、`LIT_CHUNK_MAX=8` 段。一段读完就单次调用；多段则**每段单独解读**（提示词明确说「这只是第 N/M 段，不要据标题推测全文」），再用 `litMerge()` 归并：去重、按重要性排序、冲突取更具体的一条。
- `litSingle()` 抽出「单次调用 + JSON 校验 + 失败重试一次」，`litAnalyzeCore` / `litMerge` 共用。
- 分段时逐段进度写进界面（`litAnote`）：「正在读第 2/3 段…」「正在把 3 段结论合并…」。
- `aiMeta` 改为 `{at, chars, pages, chunks, emptyPages}`，**去掉 truncated**。详情里显示「分 N 段全读」。

### 10.13 扫描页：检测 + 精确告知 + 合并粘贴
- `pdfExtract(src, onProgress)` 现在**逐页**统计 `pageChars`，一页少于 `LIT_PAGE_MIN=120` 字即判为「没有文字层」，收进 `emptyPages`。
- 只有**总字数**够不够的判断是不够的：必须把「哪几页缺」暴露出来，否则用户以为读完了。
  详情里常驻黄条：`⚠️ 第 1、3 页没有文字层（扫描/图片页），这几页的内容没参与分析`。
- 补救路径：`litLastExtract` 缓存最近一次抽取的正文；「粘贴正文」弹窗据此给出
  **「与 PDF 已抽到的正文合并」**勾选项，并把提示改成「把第 1、3 页贴进来」。合并后清掉 emptyPages 告警。
- 批量导入同样逐页统计、同样报 `⚠️ 第 N 页无文字层`，并把 `chunks/emptyPages` 写进新记录。

### 10.14 对照阅读
**需求**：用户要「论文对照来看」。六维内容都是长文本，**表格列宽会被压扁**，所以不采用表格：
以**维度为锚点**，同一维度下多篇并排。

- 入口：多选（2–4 篇）→ 工具条「对照」。`litCompare` 存 id 数组；`renderResearchLiterature` 开头
  `if(litCompare.length>=2)return renderLitCompare();`，即**复用文献库这块位置**而不是新开标签页（不增标签、天然全高、有返回键）。
- 布局：顶部参与文献卡片 → 6 个维度小节（每个小节内 N 篇并排）+ 引用格式小节；
  桌面 `.cmp-grid.n2/n3/n4` 多栏，窄屏单列纵向堆叠。每格标注 `#序号 首作者 年份`。
- 未分析的格子显示「未分析」，顶部提示有几篇没做完。
- 「让 AI 对比这几篇」：把各篇六维拼成提问发给**共用的**科研 AI 弹窗（`resAiModal()` 后 `resAiSend()`），
  要求交叉对比理论取向/方法差异/研究不足拼出的选题/综述组织方式。**提问里写明「我标了未分析的就明确说缺数据、不要猜」**——实测模型确实会照做。
- `renderLitCompare` 里若有效文献不足 2 篇要**先 `litCompare=[]` 再回退**到列表，否则会无限递归。

### 10.15 本轮踩坑
1. **同名注释坑正则（第三次）**：`index.html` 里 CSS 与 JS 各有一条 `/* ===== 科研进程内嵌 AI 面板 =====`。
   用 `indexOf` 定位区间必须先确认命中的是哪一条（JS 那条后面直接换行，CSS 那条后面跟 ` */`）。
2. **补丁脚本要用「正则整段替换 + 命中计数」**，任一项不是恰好 1 次就整体不写入。`[\s\S]*?\n\}` 惰性匹配函数体很好用。
3. **改批量导入时别忘了同步**：`paperFromImport` 的 aiMeta、导入进度文案、`litAnalyzeCore` 的 onStep 回调——一处漏改就会出现「单独分析对、批量导入还是旧行为」。
4. **沙箱脚本要先 `mkdirSync(SB)` 再 `copyFileSync`**，否则父目录不存在，复制会全部被 `try{}catch{}` 静默吞掉（表现为「服务起不来：Cannot find module server.js」）。
5. 沙箱里跑需要模型的测试：临时把 `data/ai-config.json` 复制进沙箱，**收尾必须连同沙箱一起删掉**（里面是用户的 API Key）。同时删掉 `muan-pdfdiag` 这类 PDF 副本目录。

### 10.16 大弹窗、文献序号与排序（2026-09-23 三版）
用户反馈「科研 AI 弹窗设计过小、布局不合理，对话框要完整方便查阅；文献需要序号排序」。

**① 科研 AI 弹窗改成大窗**
- `openModal(title, html, opts)` 新增第三参数；`opts.wide` → `#modalBox` 加 `modal-lg` 类。
  基础 `.modal` 只有 `max-width:520px`，长回答在弹窗里根本展不开。
- `.modal.modal-lg`：桌面 `max-width:860px; height:88vh`；手机 `height:93vh`（原来 88vh 的 bottom sheet 不够）。
  关键是 `display:flex;flex-direction:column;overflow:hidden` —— **把滚动交给内部对话区，弹窗本身不滚**。
- `#resAiBox` / `.res-ai-modal` 逐层 `flex:1;min-height:0`，`.res-ai-log{flex:1;min-height:0}`。
  这样对话区从写死的 `max-height:240px` 变成撑满剩余空间（桌面实测 555px 高）。
  链条上任何一环漏了 `min-height:0`，flex 子项就不会收缩，输入框会被挤出屏幕。
- 头部改成 `.res-ai-hd`：状态点放在副标题行 *内部*（`display:flex;align-items:center`），
  比让点独立成列更容易对齐（独立成列时 `align-items:center` 会让它飘在两行文字中间）。
- 空对话时提示用 `.res-ai-log>.res-ai-hint{margin:auto 0}` 垂直居中。
- **`openModal` 只有 2 个参数，多传的第 3 个会被丢掉**——`askConfirm` 也踩过同样的坑（见 10.11），
  项目里所有看似能接配置的老函数，改之前先 `grep` 它的真实签名。

**② 文献固定序号 + 排序**
- `litNo(id)`：按 `papers` 数组（录入顺序）返回 1-based 序号；`litSortList(list)` 按 `litSort` 排新数组。
- 序号是**固定的**（跟着文献走），不随排序变化——这样「第 5 篇」在任何排序下都指向同一篇，
  写笔记、与人讨论、对照视图里对号都不会错位。脚注里写明了这一点。
- 排序方式 `LIT_SORTS = 录入顺序 / 年份 / 作者 / 状态 / 标题`；年份**重复点击翻转升降**（`litDir`），
  chip 文案动态显示 `年份 ↓` / `年份 ↑`。
- 排序只改展示顺序：`renderResearchLiterature` 里 filter 之后再 `list=litSortList(list)`，
  必须在 `litVisibleIds` 之前（否则「全选本页」和实际列表不一致）。
- 排序持久化到 `muan.litS` / `muan.litD`，与 `muan.litV` / `muan.litF` 同一套路。
- 无年份的文献**统一排最后**（不管升序降序），别让它们霸占开头。
- 序号占位与多选勾选框**同列切换**（非多选显示序号，多选显示 `.lit-pick`），不额外占宽度。
- 引用格式库、对照视图（`.cmp-card` / `litCompareAbbr`）也统一用 `litNo`，
  原来对照里用的是 `#'+(i+1)`（列表位置），换成固定序号后才能与库内其它地方对上。

**③ 顺手修掉的真 bug**
- **刷新 / 重开应用后对话看着像丢了**：记录其实一直在 `localStorage['muan.aiSessions']`，
  但 `aiSessId` 没持久化，重载后 `chatMessages` 为空，对话页一片空白，得去历史列表点开。
  修法：加 `aiSaveSessId()`，在 `persistActive` / `aiOpenSession` 写入，`aiStartNew` / `aiDelSession` 清除，
  启动时按 `muan.aiSessId` 找回对应会话并回填 `chatMessages`。
- **列表标题过长**：手机上一条标题占 4 行，一屏放不下两条。`.lit-card .body>.title` 加两行截断，
  `.lit-card.open .body>.title` 放开；「已精读」标记从标题里移到元信息行，否则会被截断吃掉。

**④ 测试提醒**
- 排序、序号这类仅涉及展示的改动**不需要 AI**，沙箱可以只复制 `muan.db.json` + `media/`，
  **不复制 `ai-config.json`**，收尾压力小得多。
- 端口探测：`server.js` 遇到 8765/8766 被占会自动往上试。**收尾只停自己起的那个端口**
  （否则会误杀用户正在用的应用，见 10.10 的教训）。

### 10.17 全局设计体系统一 + 窄屏可读性（2026-09-23 四版）
用户要求「自检文献库所有页面，并优化全局设计（功能分区、模块、字体），更高级简约，同时保证查阅清晰」。

**先量化，再动手。** 写脚本统计 `index.html` 里的字号/圆角/emoji 分布，问题一眼可见：
- 字号 **25 级**（含 10.5 / 11.5 / 12.5 / 13.5 / 14.5 五个半像素档，共 110 处）
- 圆角 **19 级**（4/5/6/7/8/9/10/11/12/13/14/15/16/18/20/24/30 + 50% + 999px）
- emoji **101 种 / 271 次**，与 28 个线性 SVG 图标混用

**① 令牌统一（脚本批量替换，带命中计数）**
- 字号阶梯：10.5→11 / 11.5→12 / 12.5→13 / 13.5→14 / 14.5→15，半像素全部消除（25 级 → 19 级）。
  **别碰 `input,select,textarea{font-size:16px}`**——那是防 iOS 聚焦缩放的，不能归并。
- 圆角阶梯：4/5→6、7→8、9→10、11/13→12、15/16→14、20→18、24/30→20（19 级 → 9 级）。
  正则用 `border-radius:(\s*)Npx`，**要求紧贴数字**，这样不会误伤多值写法（`0 4px 4px 0`、`18px 18px 0 0`）。
- `--shadow` 从 `0 6px 24px 10%` 换成双层（`0 1px 2px 5%` + `0 10px 22px -14px 20%`），卡片从"整块浮起"变"贴地"；`--line` 16%→13%。

**② 指标格（KPI）组件**
科研概览原本 6 张全宽卡（每张一个数字）铺满整屏——根因是手机断点里 `.g2,.g3,.g4{grid-template-columns:1fr}` 把网格全压成单列。
新增 `.kpi-grid`（手机 2 列 / 桌面 3 列）+ `.kpi`，6 个指标 3 行装完，省下一半屏幕。
**给 KPI 单独开类比改 media 更安全**——那些 `.g2` 里也有图表卡，单列是对的。

**③ 图标统一**
- `renderSettings` 的「背景」一行用 `ico('image')`，但 **ICONS 里从来没定义 `image`** → 图标一直是空白。补上 lucide 的 image 路径。
  **排查手法**：脚本抽出 ICONS 所有键，与源码里所有 `ico('xxx')` 调用求差集（注意 `ico(r[1])` 这类动态传参要单独人工核对）。
- 12 处卡片标题用 emoji，全部换成线性图标（gift / inspiration / book / edit / target / news / file / research）。
  **替换时必须先判断这段 HTML 在哪种字符串里**：模板串用 `${ico('x')}`，单引号拼接串用 `'+ico('x')+'`，双引号拼接串用 `"+ico('x')+"`。
  判断错会让图标名当字面量显示在页面上。**改完必须逐页搜 `detail.innerHTML.indexOf('ico(')` 确认没有泄漏。**
- 补 `button.btn svg{width:15px;height:15px}`（原来只有 `.mini-btn` / `.icon-btn` 有尺寸规则，按钮里塞 SVG 会尺寸失控）。

**④ 窄屏可读性**
- **课表**：一个格子塞了课程名 / 分类标签 / 教师 / 地点 / 周次 / 时间 / 删除，窄屏被压成竖排。
  给次要信息加 `.c-extra` 标记，手机断点隐藏，只留课程名 + 地点（`.course-cell .title` 11px）。
  课表横滚已有（`.card table{overflow-x:auto}`），不用另加容器。
- **标签行**（科研 9 个 tab 在手机上折成 3 行）：窄屏改 `flex-wrap:nowrap + overflow-x:auto`，一行 37px，省 70px。
- `.empty` padding 18→14px。

**⑤ 顺手修的**
- 「我的」页编辑按钮原本是 `✏`（U+270F 无变体选择符），在某些字体下渲染成一条细横线，换成 `ico('edit')`。
- 签到按钮加图标后文字被压成竖排（"已/签/到"）——根因是 `.row>*{flex:1;min-width:0}` 允许按钮收缩。
  给按钮 `white-space:nowrap`，并把按钮组改用 `style="display:flex"` 绕开 `.row` 的 flex:1 规则。
- 对话页输入框 placeholder 三行（"打字、说话，或添加图片 / 文件…（Enter 发送，Shift+Enter 换行）"）把输入框撑高，精简为一句。
- 布局微调类改动**不需要动 data-action 白名单**，但每次仍要跑语法 + 全量视图回归（本例 217 个动作、15 导航 + 9 科研标签全过）。

**⑥ 沙箱注意**
- 审查用沙箱**改端口**：在副本 `server.js` 里把 `const DEFAULT_PORT = 8765` 改掉（它是硬编码、不读环境变量，只会自动递增）。
  这样绝不会和用户正在用的 8765 撞车，也不必去 kill 别人的进程。
- 纯设计改动**不复制 `data/ai-config.json`**。
- agent-browser 长时间连续 eval 后可能出现 `getElementById('detail')` 返回 null（页面上下文丢失），**重新 `open` 一次即可**，不是代码问题。

### 10.18 文献关联星图（2026-09-23 五版）
用户要求「直观展示文献之间的联系及强弱关系」。

**设计决定：关联必须可解释，不调模型。**
强度由六项可核对字段算出——理论视角标签重叠(×3/项) / 分类标签重叠(×1.5/项) / 同一期刊(+2) /
同作者(+2.5) / 年份相差≤2(+0.8) / 标题 2-gram 重合(≤+1.5) / 摘要+核心发现的 2-gram Jaccard(≤+2)。
鼠标停在线上会显示「同理论 · 议程设置理论 · 内容重合 12%」——用户能核对，也知道该补哪个字段。
**不调模型**的另一个好处：同一份文献库每次画出的图完全一样。

**实现要点**
- 第 6 个视图 `['graph','关联星图',…]`，`renderResearchLiterature` 里 `if(litView==='graph')return renderLitGraph(all)` 短路。
  复用文献库位置，不新增标签页——和「对照阅读」同一套路。
- Canvas 力导向，不引外部库：斥力 + 边引力（关系越强拉得越近）+ 向心 + 阻尼 + 限速。
- **离线 settle**：打开时先同步跑 150–220 帧把图摇匀，再交动画接管。否则用户要盯着它飘几秒。
- 交互：拖动摆位 / 点节点高亮其邻居并淡化无关节点 / 悬停连线看原因 / 点清单项跳选。
  **canvas 内的事件不走 data-action 委托**，必须 `addEventListener` 手动绑（和拖放同理），用 `cv.dataset.bound` 防重复绑。
- 下方清单：选中时列该篇的邻居，未选中时列全库最强关联 Top 8，都是 `data-action="lit-graph-node"` 可点。

**这一版踩的坑（都是真金白银）**
1. **canvas 的像素尺寸必须自己设**。`canvas` 默认 300×150，CSS 只有 `width:100%;height:58vh` 时它会被**拉伸**——
   于是坐标系和可视区对不上，节点全画到屏幕外。更隐蔽的是：如果 boot 里先把 `st.W/st.H` 设成 CSS 尺寸，
   draw 里「尺寸变了才重设」的判断就永远不触发，`canvas.width` 一直是 300。
   **正确做法**：在 boot 里就 `cv.width = clientWidth * dpr`，并把 CSS 尺寸和像素尺寸分开记账。
   排查手法：读 `cv.clientWidth/clientHeight` 与 `cv.width/cv.height` **是否相等**，不等就是这个坑。
2. **斥力必须限速**。不加单帧位移上限，第一帧的斥力直接把节点弹到画布边缘。
3. **宽画布不能用面积算理想距离**。`k = sqrt(W*H/n)` 在 1000×520 的画布上给出 150px+，
   4 个节点被摊到四个角。改成 `clamp(70, 140, sqrt(W*H/n)*0.42)`，再加**硬约束**（把节点投影回半径 RR 的圆内）——
   软边界力在宽画布上压不住斥力，只有硬约束能保证「不管参数怎么调都在可视区中部」。
4. **桌面画布要限宽成近正方形**：圆形节点群放在宽矩形里会左右空、上下顶。`.gph-wrap{max-width:660px;margin:0 auto}`。
5. **强度归一化要用「库内相对值」而不是绝对分**。绝对分阈值在字段丰富的库和字段稀疏的库里表现天差地别——
   实测用户那个 4 篇的库（四篇理论视角各不相同）在绝对阈值下**一条线都画不出来**，看着像坏了。
   改成「先收所有达到底线的对，再按库内最高分归一化」，最强的对恒为 1.0，一眼看到的就是这个库里最紧的关系。
6. **入口不能只藏在折叠的筛选区里**。星图是自成一屏的视图，若不渲染视图 chips，而筛选区又是折叠状态，
   用户进来就没有任何切出去的入口——和之前引文库「进去出不来」是同一类问题。
   现在：星图内渲染 chips（和引文库一样）+ 文献库标题右侧加「关联星图 ›」直达入口。
7. 验证布局别靠肉眼：**扫描 canvas 像素**求绘制范围（`getImageData` 找 alpha>40 的边界），
   看「占画布百分比」和「相对中心的偏移」。定位节点则可以找「水平连续 accent 色像素 ≥11」的簇，
   拿到真实坐标再模拟 pointerdown/up——比猜坐标准得多。

### 10.19 星图视觉设计（2026-09-23 六版）
用户反馈「星图设计请优化」。第一版能画出关系，但视觉上只是个「白底 + 一堆同色小圆」，看不出结构。

**四个改动，按收益排序**

1. **节点按理论派别着色**（收益最大）
   `litGraphClusterKey(p)` 取 `theoryTags[0]`，没有则退到 `tags[0]`。同一派别同色，
   色板 6 色低饱和自然色（`#2f6b4a / #3f6ea8 / #c08a3e / #7a5aa8 / #a9524e / #3f8b8b`），
   明暗主题下都能看清。篇数多的派别排前面占前几个颜色。
   **配套：同聚类弱势引力**（tick 里加，力 0.014、目标距离 `k*0.72`），同色节点会自己聚成一团，
   不用看颜色也能看出分组。
   图例跟着改成「● 评价理论 1 ● 国家形象传播 1 …」——**颜色必须有解释，否则只是花**。

2. **标签常显，且内容不与颜色含义重复**
   颜色已经表示理论派别了，标签再显示理论名就是浪费。改成显示 **首作者 + 年份**：
   中文名直接取（「高贵武」），英文取姓（「Huang 2020」）——`litGraphShortLabel()`。
   标签带同色 8–15% 透明度的圆角底，压在连线上也读得清。
   篇数 ≤14 时全部常显，超过则只显示选中/悬停/邻居，避免糊成一片（`litGraphState.showLabels`）。

3. **悬停即聚焦**
   原来「聚焦」只在选中时生效。现在 `focus = selIdx >= 0 ? selIdx : st.hot` ——
   鼠标划过节点就把它和邻居留下、其余淡出，探索成本从「点一下」降到「划过去」。

4. **节点光晕 + 中心底纹 + 双击进详情**
   - `p.deg >= 2` 的节点画一层同色径向渐变光晕（半径 2.5R、透明度 0.24），枢纽文献自己浮出来。
   - 画布铺一层以中心为原点的极淡径向光（0.06 → 0），视线自然落在中间。
   - **双击节点 → 回列表并展开这一篇**（`litOpen=id` + `renderView()` + `scrollIntoView`）。
     再配一张选中信息卡（序号色块 + 标题 + 题录 + 理论视角 + 关联条数 + 「在列表中打开」）。
     这三样加起来，星图才从「一张图」变成「一个能用的入口」。

**验证手法（这次很省事）**
扫描 canvas 像素定位节点：找「水平连续同色像素 ≥12」的行段，按距离 <24px 聚类，得到每个节点的真实圆心，
再拿这些坐标去 `dispatchEvent(new PointerEvent('pointerdown'/'pointerup'))` 模拟点击、
`MouseEvent('dblclick')` 测双击。**比猜坐标准得多**——之前用截图目测的坐标点空过两次。
另外「绘制范围占比 + 相对中心偏移」也靠扫像素算（找 alpha>40 的包围盒），
比肉眼判断「是不是居中了」可靠。

**一处容易误判**：展开的文献卡有几百 px 高，`scrollIntoView({block:'center'})` 之后它的
`getBoundingClientRect().top` 会是负数（卡片中部对齐视口中心）。用 `top > 0` 判断「是否滚到视口内」会误报失败。
### 10.20 关联星图「不强行关联」（2026-09-23 七版）

用户要求：「关联如果没有就直接散点形式即可，不要强行关联」。

**问题根源（先量后改）**：用真实库跑一遍 `litGraphScore`，4 篇对 6 对**全部**有分——
最低 0.75 分，来源只有「主题相近（标题 2-gram）」；再经 `score/maxS` 归一化被放大成 45。
等于拿噪声硬凑出 6 条线。两处机制都错：

1. **标题 2-gram 对英文是噪声**：原实现对整串去符号后取字符 2-gram，
   英文里 `al / na / is / on / en` 这类碎片互相撞车。
   #1（APEC 新闻）与 #4（APEC 气候）无关，却算出 38% 的「标题相近」——全是碎片。
2. **按库内最高分归一化**会放大弱关系：库越小、关系越弱，反而越像满分。

**改法（四步）**

1. **分词重建**：中文取汉字 2-gram，英文/数字取**整词（长度 ≥3）**，并过一遍停用词表
   `LIT_GRAPH_STOP`（中文 60+ 词：研究/分析/报道/传播/媒体/受众…；英文 the/and/study/research…）。
   同专业内篇篇都有的词不该用来算重合。测试结果：正文重合从「所有对都差不多」变成
   最高 6.7%、其余 2.8–4.5%，且共同词只剩 `apec` 这类无区分度的词——**说明这个库根本
   没有文本层面的可区分关联**。
2. **只有「硬证据」才能连线**：`litGraphScore` 返回 `sub` 标记——
   同理论视角(3/项) / 同分类标签(1.5/项) / 同刊(2) / 同作者(2.5) / 内容重合 ≥12%（最多 4）。
   **年份邻近(0.8) 与标题相似(≤1.5) 降级为加分项，只在已有硬证据时才计分**——
   它们是「关系有多紧」的调节量，不是「有没有关系」的证据。
3. **门槛与档位改绝对分**：`LIT_GRAPH_MIN = 1.5`（一项共享分类标签正好够，便于用户按提示操作见效），
   线宽 `Math.max(0.24, Math.min(1, score/9))` 不再按库内最高分归一化；
   档位 全部 ≥1.5 / 中等 ≥4 / 强 ≥7。展示成「关联度 0–100」= `min(100, score/12*100)`。
4. **无关联就是散点，并且要说清楚**：
   - 孤立节点（`deg === 0`）沿**外圈**排开（`ringX=0.32W, ringY=0.31H`），
     向心力对它们降到 0.004。不这么做会被向心力挤成中间一坨。
   - 计数文案分三种：有连线 / 档位过滤到 0（说「共 N 条，切回全部可见」）/ 库里真没有
     （说「暂无可确认的关联」）。**别把「被档位挡住」说成「没有关联」**。
   - 空态里顺手报出**全库正文重合最高的一对**及其百分比，并给出可操作路径
     （「给相关的几篇加同一个分类标签」）——否则用户看到空图会以为功能坏了。

**踩的坑**

- **硬边界要用椭圆**：原来是 `radius = min(W,H) * 0.42` 的圆，手机画布 329×490 时
  竖向只剩 138px，上下各空一大截。改 `RX = 0.44W, RY = 0.40H` 的椭圆后
  占宽 78% / 占高 73%（桌面实测）。
- **`gph-bar` 宽度预算**：手机卡片可用宽约 273px，「强度」标签 + 3 个 chip + 文字按钮
  = 300px 会折成两行。把「重新排布」改成标题行的图标按钮（补 `ICONS.refresh`，只占 26px）
  才收得回一行。
- **计数文案长度影响标题行**：`4 篇 · 1 条关联（另有 2 条低于当前档位）` 太长，
  把「关联星图」挤折行。改短成 `（2 条已隐藏）`。
- 节点基础半径 6px 在手机上偏小，提到 7px；无标签文献的默认色别用 `#5a6b62`
  （和色板首色 `#2f6b4a` 太近），用中性 `#9aa0a6`。
- **自动检测节点会漏**：扫「水平连续同色像素 ≥N」时，N 取 12 会漏掉 deg=0 的小节点
  （半径只有 6–7px），要用 ≥9 且按「聚簇像素数 ≥3」过滤。

**验证方式**：`litGraphScore` 是纯函数，直接抽出源码在 Node 里跑真实库即可——
不用起浏览器就能确认「该连的连、不该连的不连」。正反两面都测：
真实库（0 条，散点）→ 给 3 篇加同一标签（3 条，13/13/19）→ 再给 2 篇补同理论（38 分，过「中等」档）。
### 10.21 关系准则：怎样算强 / 明确 / 弱 / 无（2026-09-23 八版）

用户要求：「自行建立起科学合理的关系准则，如何算是强关系，如何是弱关系，如何是没有关系，必须要合理、科学、方便研究者查阅使用」。

#### 第一件事是给这张图定性（写进了产品里）
库内没有参考文献数据，所以这里做的是**共现（co-occurrence）证据**，**不是引文关系**——
直接引用 / 文献耦合 / 共被引才是文献计量学里最强的证据类型，等以后补上「参考文献」字段才能算。
这句话必须写在准则弹窗里，否则使用者会以为这是引文网络。

#### 核心设计判断：用「证据票数」分级，不用加权总分
理论 / 作者 / 期刊 / 主题是**不同性质**的关系，不是同一种量的多少——
「同理论」并不比「同主题」强 2 倍，把不可比的东西加权求和，得到的数字没有意义（上一版就是这样，
0.75 分的噪声经归一化变成 45，看着像强关系）。票数表示「有多少个独立角度都指向同一结论」，
这才是可解释、可复核的口径。

**四类证据，每类各计 1 票**（同类内不重复累加）：
| 证据 | 判定 | 含义 |
|---|---|---|
| 理论 | 共享 ≥1 个理论视角标签 | 同一条概念脉络 |
| 主题 | 共享 ≥1 个分类标签，**或**正文（摘要＋核心发现）重合 ≥12% | 同一议题域 |
| 作者 | 有共同作者 | 同一研究团队 / 学术谱系 |
| 来源 | 同一期刊或会议（字段非空） | 同一发表阵地 |

**分级**：
| 级别 | 条件 | 画法 |
|---|---|---|
| 强关联 | ≥3 票；或 2 票且其中含「作者」 | 粗实线 |
| 明确关联 | 2 票；或满足单项升级 | 实线 |
| 弱关联 | 1 票 | 细虚线 |
| 无关联 | 0 票 | **不画线**，留作散点 |

**两条有理由的单项升级**：仅同作者 → 明确（学术谱系关系，主题不同也值得留意）；
仅正文重合 ≥20% → 明确（正文比标签客观，标签由人或模型打）。

**不投票的两项**：年份相近（同期库里人人成立，无区分度）、标题相近（同主题标题用词本就相似，
短文本易撞词）。它们只在已有证据时作同级别内的微调（+0.8 / ≤+1.5）。

#### 实现要点
- `litGraphScore` 返回 `{score, why, ev[], level}`；`ev` 是票名数组（'理论'/'主题'/'作者'/'来源'），
  `level` 由票数 + 两条升级规则算出。旧的 `LIT_GRAPH_MIN`、`litGraphLevelMin`、`litGraphScore100` 已删。
- 档位改按**级别**筛（`litGraphPass(sel, level)`：全部 / 明确及以上 / 只看强关联），不再用分数阈值。
- 线型是有语义的：`ctx.setLineDash([5,4])` 画弱关联，粗/细由级别给 base，分数只做同级微调。
  **用完必须 `setLineDash([])` 复位**，否则后面的节点圆环会变成虚线。
- 清单徽标 `litGraphLvBadge(level)`，排序先按 `litGraphLvRank` 再按分数。
- 计数文案要给分布（`4 篇 · 强 1 / 弱 2`），不是只给总数。
- 准则弹窗 `litGraphRulesModal()`（动作 `lit-graph-rules`，`lit-` 前缀已在白名单里）；
  表格首尾列加 `white-space:nowrap`，否则「明确关联」会被折成两行。

#### 物理布局修正
- **只在 settle 之后平移一次是没用的**：随后 tick 还在跑，很快就漂回去（实测质心又偏 40px）。
  正确做法是每帧按形心偏移给**全图**加一个同样的弱推力（`gfx/gfy = 偏移 × 0.016`）——
  均匀推力不改变节点相对位置，只保证整图落在画布中央。
- 孤立节点（deg=0）受外圈力、成团的受互相吸引，两者平衡点都偏离画布中心，所以归中力是必需的。

#### 验证方式（很省事，值得复用）
`litGraphScore` 是纯函数（只依赖 `litGraphTokens` + `LIT_GRAPH_STOP`），抽源码在 Node 里跑：
- 真实库 → 0 票 0 连线（散点）
- 11 条合成用例逐条验级别：同标签→弱、同理论→弱、同来源→弱、仅同作者→明确、
  理论+主题→明确、主题+来源→明确、作者+主题→强、三票→强、仅年份→无、仅标题→无、仅正文重合→明确
- 浏览器侧再验线型（虚线/实线）、徽标、三档过滤、准则弹窗内容

#### 新增可复用脚本：`scripts/sync-repo.js`
同步仓库这件事前后手写过四遍，已固化成脚本（与本 SKILL.md 同目录下的 `scripts/`）：
拷贝 `app/index.html` 并自动脱敏 `DEFAULT_CLOUD` → 拷 `server.js` / `sw.js` / `manifest.webmanifest` / `vendor/pdfjs`
→ 泄露扫描 → 自检 `app/data` 预置图。**扫描到疑似泄露时退出码非 0，此时不要 commit。**

扫描规则的关键经验（本次修正过两处）：
- `new RegExp(re.source, 'g')` 会**丢掉原正则的 flags**，大小写不敏感的规则会静默失效——
  必须写 `x[1].flags.replace('g','') + 'g'`。
- 邮箱规则末段要求 2 位以上字母顶级域，否则 CDN 里的 `xlsx@0.18.5` 会误报；
  再用「允许的例外」正则排除 `you@example.com` 这类占位符。
- `service_role` 单独出现是警示文案（误报），真正的风险是**名字旁边跟着长凭据**：
  规则写成 `service_role: "xxx"` 或同行 32 位以上令牌，并加 `i`（环境变量常写 `SERVICE_ROLE`）。
- 改完扫描规则**必须反向验证**：造一份含真敏感值的临时文件，确认 8 类都能抓到、
  且 `xlsx@0.18.5` / `you@example.com` / `@media` 不误报。否则规则可能被改成永不命中的空壳。
### 10.22 「自然变密」下的密图可读性（2026-09-23 九版）

用户选择「自然变密」（不给正文证据设上限）。因此必须保证**库变密时图还能看**——
之前所有布局参数都是按 4 篇调的，我造了一个 40 篇的密集库才发现问题。

#### 造密集测试库的办法
`muan-dense-tools/set_dense.js`：生成 40 篇，4 个理论派别 × 3 个分类标签 × 4 种期刊 × 6 位作者。
**这个库会变成完全图**（780 对全部有连线：强 380 / 明确 400）——正好是最坏情况压力测试。
（注意：脚本不要和沙箱放同一目录，否则沙箱 `rmSync` 会把脚本自己删掉。）

#### 四个必须改的参数（都是「按 4 篇调」留下的坑）
1. **理想距离 `k` 的下限写死 70px**：40 篇时画布放不下。改为分档
   `litGraphScale(n)`：≤14 → 70／15–30 → 46／31–60 → 38／>60 → 32。
   依据是「椭圆可用面积 ÷ 节点数」开方（手机 329×490 时 ≈ sqrt(89000/40) ≈ 47，留余量取 38）。
2. **节点半径基础 7px、度数系数 1.7**：40 篇里度数全是 39，半径全变 16.5px，根本放不下。
   加 `rMax` 分档（11/8/6/5），半径 = `rBase + min(rMax, deg*degK)`。
3. **向心力必须是「单节点」量级，不能逐对累加**——斥力逐对累加（∝n），向心不衰减，
   节点一多平衡半径就被压回中心。按力学平衡推：`R = (0.22·n·k²/cP)^(1/3)`，
   要让 R 稳定就得让 cP ∝ 1/√n。新增 `litGraphPull(n) = max(0.006, 0.022·√(4/n))`。
   （实测：不改这条，40 篇只占画布 51%×34% = 缩成一团。）
4. **连线拉力必须按度数归一化**——这是密图塌陷的**真凶**：连线是「弹簧拉向固定目标距离」，
   完全图里每个节点被 39 条边同时拉，总拉力是斥力的几十倍。
   标准做法是单边强度乘 `1/√(min(degA,degB))`：枢纽节点的总牵引量才有界。
   实测改完占宽从 51% → **86%**，占高 34% → 60%，且居中。

#### 视觉层
- 连线数 >400 / >150 / >60 时整体降透明度（0.30 / 0.48 / 0.72）并收线宽（×0.72）——
  几百条线按单条的不透明度画会糊成一片深色，层次全丢；降透明度后**疏密本身成为读法**。
  悬停的那条永远画满，不被密度压暗。
- 连线 >120 条时在图上给一句可操作提示（指向「明确及以上 / 只看强关联」），**不静默改档位**。

#### 回归验证（改物理必做）
用小库（真实 4 篇）和大库（合成 40 篇）分别验：
- 4 篇：4 节点成菱形、居中偏移 (-1,4)、占 69%×58%、0 连线散点 —— **与改动前一致**（1/√deg 让 deg 1–3 的小库几乎不受影响）
- 40 篇：占 86%×60%、居中；四色聚类肉眼可分；编号可读；`强 380（另 400 条已隐藏）` 档位生效
- 15 导航 + 科研 9 标签 + 文献库 6 视图 + 星图三档：无报错、手机 390 / 桌面 1280 均无横向溢出

#### 一个反复踩的坑
补丁脚本里写 `R(name, \`...find...\`, \`...repl...\`)` 时，**别在模板串里顺手把 R 的收尾 `);` 也写进去**——
本次就在 `litGraphScale` 函数后面多写了一个 `});`，导致 index.html 语法错误，
靠 `vm.Script` 校验 + 「打印出错行上下 5 行」的定位脚本才发现。**每次写完必须立刻跑语法校验。**

#### 补：公开脚本不能含本机信息（2026-09-23 九版修正）
把 sync-repo.js 提交进公开仓库后才发现：它**硬编码了真实项目 ref、姓名、昵称、本机绝对路径**——
等于「泄露扫描器自己泄露」，而且扫描时会不断命中自己。现已改为：

- 脚本里只留**通用规则**（Supabase 密钥前缀、三段式 JWT、service_role + 长凭据、邮箱、长令牌赋值），
  不依赖任何个人标识；
- **绝对路径与个人化规则**都移到同目录 `sync-repo.local.json`（已 gitignore），
  也支持 `MUAN_SRC` / `MUAN_REPO` 环境变量覆盖；
- 扫描时**跳过扫描器自身与规则文件**（它们按定义包含这些模式，不是泄露）；
- 规则改动后仍要反向验证（造含真敏感值的临时文件，确认 8 类都抓到、`xlsx@0.18.5` /
  `you@example.com` / `@media` 不误报）。

**通用教训**：任何要提交到公开仓库的脚本，都要先跑一遍「它自己会不会命中自己的敏感词」。
`git grep -n "<本机路径>\|<姓名>\|<项目 ref>"` 是最后一道闸。
（历史提交里仍留有这些值，单纯删当前文件不能清历史——需要重写历史并 force push 才能彻底移除。）

### 10.23 星图节点显示文献标题（2026-09-23 十版）

用户原话：「星图中论文还是要显示标题」。此前节点下方只有 `litGraphShortLabel()` 的
**首作者姓 + 年份**（`litGraphShortLabel` 与 `st.showLabels` 本次已删除，删前 grep 确认无其它引用）。
换成标题后标签长度是原来的 3–5 倍，**不能无脑常显**，所以标签改成「按优先级占位 + 碰撞让位」。

#### 三个新函数（都在 `litGraphDraw` 上方）
- `litGraphClip(ctx, txt, maxW)`：**按像素宽度二分截断**加 `…`。别按字数截——
  中英混排同样 20 字宽度能差一倍，按字数截会忽长忽短。（宽度对前缀单调，二分成立，一次 ~log n 次 measureText。）
- `litGraphTitleLabels(ctx, T, labs, W)`：**统一在节点循环之后绘制**（这样标签永远压在连线与圆点之上，
  且能按优先级决定谁占位）。节点循环里只 push 候选：
  `labs.push({p, col, R, sel, hot, pri})`，`pri = (hot?6 : sel?5 : (focus邻居?4 : 1))*1000 + p.deg`。
  绘制时 `labs.sort(pri desc)`，逐个算矩形，与已放置矩形相交（水平+6px / 垂直+4px 余量）就 `return` 跳过；
  **悬停/选中的那条免避让**（forced），其余一律让位。
- 标签文案不缓存在 state 里，缓存在**节点对象**上：`p._lab` / `p._labK`（key = 字号|宽度上限），
  否则每帧都对 40 个节点重算二分截断。

#### 宽度必须分三档（第一版按画布宽度单档，手机上只放得下 11 个汉字）
```js
const dense = labs.length > 26, mid = !dense && labs.length > 10;
const baseW = Math.max(84, Math.min(W * (dense?0.27 : mid?0.34 : 0.42), dense?168 : mid?190 : 210));
const fs0 = dense ? 9.5 : 10;
```
- 手机 329×490 画布：稀疏档 0.42×329 ≈ 138px（≈14 汉字），够看出标题讲什么；密图档 89px。
- 桌面 658 宽：稀疏档被 210 上限截住（与旧行为一致）。
- 悬停/选中那条放宽到 `min(W*0.78, 340)` —— 等于「悬停看全标题」，所以 tip 里敢写这句。

#### 标签底色要用主题卡片色，不能只叠半透明
第一版沿用旧的 `litGraphAlpha(L.col, 0.14)` 淡色底，4 篇时好看，**44 篇密图下完全糊掉**：
标签下面全是连线，半透明底被穿透，文字和线混在一起。
改成 `ctx.globalAlpha = wide?0.97:0.9; ctx.fillStyle = T.surface; ctx.fill();` 再用聚类色描边
（`lineWidth` 1 / 1.4、`alpha` 0.42 / 0.75）。深色主题自动跟着 `--surface` / `--ink` 翻转，无需特判。
（`T.surface` 来自 `getComputedStyle` 的 `--surface`，五个主题里都是 6 位 hex，直接用。）

#### 贴边要收进来
`lx = Math.max(4, Math.min(W - lw - 4, lx))`，并且 `fillText` 的 x 必须用 `lx + lw/2`
（不能再用 `p.x`，否则 clamp 之后文字从气泡里跑出去）。

#### 怎么验证（canvas 拿不到 state，只能读像素）
`litGraphState` 是顶层 `let`，agent-browser 的 `eval` 在隔离域里**取不到**（`typeof` 为 undefined），
所以不能用它断言「画了几条标签」。可行的办法是读画布像素反推节点坐标，再派发真实事件：
1. `getImageData` 找 `r,g,b ≥ 250` 的纯白像素（圆内序号是 `#fff`），聚类后留 **宽 ≤18 / 高 ≤16 / n ≥5** 的簇
   ——这一条同时把标签气泡过滤掉（气泡是 surface 色，到不了 255）。
2. 用**半径 9px 环形采样**数「命中 6 个聚类色（容差 40）」的样本数，区分节点与普通文字：
   节点 27–30/30，文字 0/30。
3. `cv.dispatchEvent(new PointerEvent('pointermove',{clientX:r.left+cx, clientY:r.top+cy, bubbles:true}))`
   触发悬停（`pointerleave` 取消），再截图看标签是否展开成完整标题。

#### 截图与命令的坑（本次踩了两条）
- **元素截图会被 sticky 顶栏污染**：`.gph-cv` 高 560px 超过视口高，`screenshot "#litGraphCv"` 要滚动拼接，
  于是 `main > header.topbar`（sticky）被拼进图中间，**看起来像「画布一半是空白、只有一个节点」**——
  实际是我误判了渲染。正解：先 `document.querySelector('.topbar').style.display='none'`，
  需要贴合时再把画布 inline 高度压到视口内，或直接 `screenshot --full` 整页截图。
- `agent-browser screenshot` 的**第一个位置参数是 selector**，路径要放第二位，或统一用 `--screenshot-dir`。
  视口是 `agent-browser set viewport 390 844`（**不是** `viewport 390 844`，会报 Unknown command）。

#### 交付与回归（本次实测）
- 4 篇（真实库）：4 条标题全部可读、散点无连线、居中正常。
- 44 篇合成库（900 条连线）：标签自动让位后约 15 条可见，密图档字号 9.5、底色压住连线，仍可读。
- 16 篇中等库（新档位）：手机 329 宽下 16 条里显示 12 条，标题能看出主题。
- 深色主题、手机 390 均验过；15 导航 + 科研 9 标签两轮：`ovf0`、`window.onerror` 0 条。
- **用户可能正在用同一份真实库**：本次 17:44 真实库从 4 篇变 9 篇（用户自己新增的），
  沙箱（副本 + 8768 端口）的做法保住了这一点——收尾只停自己的 8768，不碰用户的 8765。

### 10.24 桌面组件（Electron 第二窗口）· 2026-10-06

用户要求把木案功能以「桌面组件」形式常驻桌面。**方案是 `main.js` 里多开一个 `BrowserWindow`，
不是另做一个软件、也不是装 Rainmeter**——数据与服务全部复用，所以天然一致、且可逆。

#### 为什么不用 Rainmeter / Wallpaper Engine
桌面组件要读写 `muan.db.json`、调 `/api/ai/chat`，Rainmeter 得走 HTTP 拉数据再模拟点击写回，
是**两套数据 + 同步逻辑**。Electron 第二窗口是同一个进程的第二个页面，`/api/*` 直接可用。

#### 新增文件
- `app/widget.html` —— 组件本体，单文件（CSS+JS 内联），**LF 换行**（不像 index.html 是 CRLF）
- `app/widget-preload.js` —— `contextBridge` 窄接口，只暴露 6 个方法
  （`stateChanged/hideWidget/toggleWidget/getWidgetState/setPassThrough/openExternal/openMain`）
  **刻意不给 filesystem、不给任意 `ipcRenderer.on`**：组件页是注入面最小的那个页面
- `data/widget.json` —— 组件自身配置（enabled / passThrough），**不进 muan.db.json**，
  这样卸载时删一个文件就干净，不污染主数据

#### 四个必须记住的实现要点

1. **`workAreaSize` 不能用来算 x**。窗口坐标相对**显示器左上角**，而 `workAreaSize` 已扣掉任务栏，
   用它算 x 会让组件往左偏一个任务栏宽度（实测偏 337px，正好压到屏幕中间偏右）。
   正确写法：**x 用 `display.size`，y/height 用 `workAreaSize`**（这样才不压任务栏）。
   ```js
   const full = screen.getPrimaryDisplay().size;      // x 用它
   const work = screen.getPrimaryDisplay().workAreaSize; // y/h 用它
   x: full.width - WIDGET_W - MARGIN, y: (work.height - h) / 2
   ```
2. **透明窗口 + flex 布局必须给 grow 卡片 `min-height` 下限**。
   只写 `.card.grow{flex:1 1 auto;min-height:0}` 时，总高超出容器会把它们**一路压到 0 高、
   内容整块裁掉**——第一版实测「实时热点」和「小报与日报」只剩标题行，截图才看出来。
   改 `min-height:104px` + `.card.grow .bd{flex:1 1 auto;min-height:0;overflow-y:auto}`。
   配套：`#root` 要 `overflow-y:auto`，否则内容超窗口就整体溢出看不见。
3. **`handleAction` 不是 async 函数**。新增分支里**不能写 `await`**，
   要用 `window.muanAPI.xxx().then().catch()`，否则整份 index.html 语法错误。
4. **`ELECTRON_RUN_AS_NODE=1` 会污染本机环境**。这个变量在本机是**已设置**的，
   直接 `electron xxx.js` 会以纯 Node 模式启动，`require('electron').app` 是 `undefined`。
   验证 Electron 代码必须 `env -u ELECTRON_RUN_AS_NODE ./node_modules/electron/dist/electron.exe <dir>`。
   另外 electron 只吃**目录或包**，传单个 js 文件会被 package.json 的 main 覆盖 → 也要用临时目录。

#### 置顶层级的选择
`setAlwaysOnTop(true, 'screen-saver')` 而不是默认的 `'normal'`：
`normal` 会被全屏游戏/视频盖住，`screen-saver` 则浮在普通窗口之上但**仍让全屏应用盖住它**——
这正是桌面组件该有的行为（工作时可见，看全屏时不碍事）。

#### 数据接口：新增只读的 `/api/widget/state`
组件每 15 秒拉一次。若走 `/api/state` 会把整份库传一遍（含文献六维正文、media 引用），
既慢又没必要。新接口只挑组件要用的字段（settings/todos/courses/inspiration/papers/timeBlocks/reviews/log），
体积小一个数量级。**组件要写数据时仍走 `/api/state` 整份覆盖**，与主工作台同一条路径。
组件侧 `mutate(fn)` 的写法是**先 `loadState()` 再改再存**，避免与主窗口同时写导致互相覆盖。

#### 主题跟随的坑
组件是独立页面，`state.settings.dark/color` 变了它不会自动知道。
解法：组件每次 `render()` 都调 `applyTheme()` 读 `state.settings` 重设 `data-theme`/`data-color`；
主窗口侧在 `themeChanged()` 里通过 IPC `state-changed` 通知组件重读。
**组件 CSS 必须把 5 套主题色（含 dark × 4 色）都写全**，只写浅色会导致深色模式下文字全白底白字。

#### 鼠标穿透的实现与代价
`setIgnoreMouseEvents(true, {forward:true})` —— 开启后组件**完全不拦桌面点击，鼠标移上去也点不到**。
这是用户明确要的行为（"不挡事"），但代价是：穿透状态下无法在组件上勾选待办。
所以做成**可切换**，在「我的 → 桌面组件」里，并持久化到 `data/widget.json`。

#### 点击白名单（第四次踩同一个坑）
新增 `widget-toggle` / `widget-passthrough` 两个 `data-action`，
**必须同步在 `document.addEventListener('click')` 的白名单表达式里加 `a.startsWith('widget-')`**，
否则点击**静默失效、零报错**。审计脚本照旧（编译白名单表达式成判定函数再逐条验），
本次 237 个动作全覆盖。

#### 回归结果（沙箱 8768 端口，副本，不碰用户 8765）
- 组件：7 张卡、真实数据渲染正确、0 运行时错误；深色主题 + 4 套主题色均已验
- 端到端：勾待办 → 落盘（`doneAt` 已写）→ 还原；灵感速记 → 落盘（`id`/`createdAt`/`cat` 齐）→ 还原；
  卡片折叠 bd 高度 0 ↔ 112.75；页签切换；兴趣领域保存后日报出命中统计
- 主工作台：15 导航真实点击，**全部 ok、ovf=0、0 错误**；设置项 7 行（`so-widget` 弹窗内容正确）
- Electron 参数：transparent/frame/alwaysOnTop/setIgnoreMouseEvents 全部被接受无报错；落点右缘 18px、不压任务栏

#### 卸载设计（用户第一原则：可逆、删了不影响电脑）
`卸载桌面组件.ps1` + `.bak-widget-20261006/` 备份目录（main.js / index.html / server.js）。
脚本**先检查备份存在才动手**，否则直接中止不做半吊子改动。
删 `widget.html` / `widget-preload.js` / `data/widget.json`，恢复 main.js / index.html。
**不写注册表、不改系统设置、不装驱动或服务**。
`server.js` 默认保留（只多一个只读接口），要还原就用备份里的 `server.js.bak` 覆盖。

#### 沙箱纪律（本次又验证了一次）
沙箱端口**改 `server.js` 里的 `const DEFAULT_PORT`**（硬编码、不读环境变量），
但**停服务时只能停自己起的那个端口**——用户可能正在用 8765。
另外 `nohup ... &` 起的进程会随 Bash 工具的 task 结束被回收，
**要让服务常驻必须用 `run_in_background: true` 单独起**（它给的 task_id 不会被后续命令清掉）。

### 10.25 「木案打不开」的诊断与两个真 bug（2026-10-06 晚）

用户在改完组件后说"打不开"。**排查后确认组件代码没问题，根因在 `main.js` 原有逻辑 + 环境变量。**

#### ① `ELECTRON_RUN_AS_NODE` 是本机的**系统级**环境变量（不是会话临时）
`$env:ELECTRON_RUN_AS_NODE` 实测 = `1`，是**永久设置**的。后果：
electron 以纯 Node 模式启动 → `require('electron').app` 是 `undefined`
→ `app.whenReady()` 抛错 → **窗口永远不出来，且启动器看不出原因**。
- 三个启动器都处理了：`.bat` 用 `$env:X=$null`、`.vbs` 同、实测 `Test-Path Env:` 返回 `False`（PS 5.1 里 `$null` 是**真删除**，不是设空串）
- **在 `main.js` 里 `delete process.env.ELECTRON_RUN_AS_NODE` 是无效的**——
  Electron 在 `require('electron')` 之前就定型了。实测对照：
  `ELECTRON_RUN_AS_NODE=1` 跑 → 打印"启动失败"；`env -u ELECTRON_RUN_AS_NODE` 跑 → 正常。
  这个 delete 只能当**兜底 + 防止污染 server.js 子进程**，别指望它能救主进程。
- 在 main.js 里检测 `!app` 时**给出可读的报错文案**（原来是无声的 `TypeError`）。

#### ② 真 bug：端口顺延时健康检查必然误判（这是"打不开"的直接原因）
`server.js` 端口被占用会**自己顺延**（8765→8766→…），但真实端口号**只在 stdout 打出 `MUAN_LISTENING=` 时才知道**。
原 `startServer()` 只探 `actualPort` 那一刻的值 → 顺延时探测全部失败 → 12 秒后 `cb(false)`
→ **窗口照样创建，但 `loadURL` 指向一个没有服务的端口** → 用户看到"打不开"。

**修法**（`startServer` 重写为 async 探测）：
1. 监听 stdout 的 `MUAN_LISTENING=` 记为 `reported`；
2. `reported` 有值就只探它；**还没报出来就扫 `PORT..PORT+20`**；
3. 用 `http.get({host:'127.0.0.1', timeout:1200})` 逐个探，探到即 `cb(true, port)`；
4. 最多等 15 秒；日志打 `数据服务端口 = N` / `数据服务就绪 :N`（**排查时先看 muan.log 这两行**）。

配套：`muan.log` 现在会记录端口探测过程——**"打不开"类问题第一件事就是读 `muan.log` 和 `server.log`**。

#### ③ 诊断这类问题的正确顺序（别一上来就改代码）
1. 读 `muan.log`（看有没有 uncaughtException / 端口探测日志）
2. 读 `server.log`（看端口有没有顺延到 8766）
3. `netstat -ano | grep 876x` —— 分清 `LISTENING` / `TIME_WAIT`：
   **只有 TIME_WAIT 说明服务当前没在跑**（我曾把 TIME_WAIT 误读成"被占用"）
4. `curl localhost:8765/api/health` 实测，别只看 netstat
5. `Get-Process electron` 看 `MainWindowTitle` 和 `Responding`
6. `Get-CimInstance Win32_Process -Filter "Name='node.exe'"` 看 cmd 全文 ——
   本机常驻好几个 node（WorkBuddy 的 sheetagent / weixinpay 插件），**别把它们当木案的残留进程误杀**

#### ④ 本机环境的两条硬约束（写测试脚本时会撞）
- **`ELECTRON_RUN_AS_NODE=1` 已设置** → 任何跑 electron 的验证必须 `env -u ELECTRON_RUN_AS_NODE electron.exe <目录>`
  且 **electron 只吃目录或包**（传单个 js 会被 package.json 的 `main` 覆盖，`app` 变 undefined）
- **安全策略拦截**：`powershell ...` 从 Bash 调被拦；PowerShell 工具里 `New-Object -ComObject`、
  `Start-Process cmd /c` 也被拦。**只能用 `run_in_background: true` 直接跑 electron.exe**。
  `Start-Process electron.exe`（不带 cmd）能跑，但**进程会随 PowerShell 会话结束被回收**，
  不能用它判断"木案是否正常启动"——必须用后台 task 起。

#### ⑤ 排查时不要动用户真实库
`data/muan.db.json` 全程只读（沙箱是副本 + 8768 端口）。
验证后确认过：真实库时间戳仍是改动前的日期，未完成待办数与测试前一致。


### 10.26 组件可配置化 + 三个真 bug（2026-10-06 深夜）

用户要求：① 主界面没有开启入口 ② 不同人想放的组件不同，要能自由选择 ③ 要能按桌面布局和大小调整。

#### 架构：模块注册表 + 两个配置文件
- **模块定义在 `widget.html` 的 `MODULES` 数组**：`{id,name,desc,on,grow}`。
  加新模块只需在数组里加一项 + 在 `BODY` 里给个渲染函数，设置面板的勾选框**自动多出一个**——不要在渲染函数里写 `if(cfg.showXxx)`。
- **组件显示配置存 `localStorage['muan.widget.cfg']`**（模块开关 / 顺序 / 宽度 / 边距 / 贴边 / 密度 / 透明度 / 兴趣领域）。
  **不进 `muan.db.json`**：这是"这台机器的桌面偏好"，不是"这个用户的数据"，卸载时删一个键就干净。
- **窗口尺寸/位置不归渲染管**：`widget.html` 改完 `cfg` 后调 `muanAPI.applyBounds({width,margin,anchor,density})`
  → `main.js` 的 `applyWidgetBounds()` → `setBounds()`。两边各管一摊。

#### 窗口定位：`widgetBounds(opt)` 的坐标口径（最终版）
```js
const full = screen.getPrimaryDisplay().size;         // x 用它
const work = screen.getPrimaryDisplay().workAreaSize; // y / 高度 用它
x = anchor含'left' ? margin : (full.width - w - margin)
y = anchor含'bottom' ? (work.height - h - margin)
  : anchor含'top'    ? margin
  : Math.round((work.height - h) / 2)                 // 默认垂直居中
```
六档 anchor：`right / left / top-right / bottom-right / top-left / bottom-left`。
宽度 clamp 到 260–460，边距 clamp 到 0–120。
**验证方式**（很有用，不必真开窗口）：把 `widgetBounds` 复刻进一个临时 electron 目录，
遍历 13 档参数断言 `x>=0 && x+w<=full.width && y>=0 && y+h<=work.height`，一次跑完。实测 BAD=0。

#### 三个真 bug（都是本次踩的）

**① `<span>⚙</span>` 里的 emoji 会生成带 `data-*` 属性的 `font-emoji` 子节点，劫持事件委托**
现象：点组件右上角齿轮，设置面板**永远打不开**，且零报错。
排查手法（值得复用）：在页面里列出 `e.target` 对所有分支选择器的 `closest()` 结果——
```js
['[data-ctab]','[data-mtog]',...,'#btnCfg'].map(s=>s+'='+(t.closest(s)?'HIT':'-'))
```
结果打出 **`[data-density]=HIT`**：Chromium 把 `⚙` 渲染成一个带 `data-density` 属性的
`font-emoji` 节点，`e.target` 正是它，于是命中「信息密度」分支并 `return`，后面的 `#btnCfg` 分支永远轮不到。
**修法两件一起做**：a) 顶栏按钮 `<span>` 改 `<button>`（button 不生成 font-emoji 子节点）；
b) 配置类选择器全部加前缀（`data-density` → `data-wdensity`），避开标准属性名。
**一般规律：自定义 `data-*` 不要用 `density`、`size`、`color` 这类可能撞上浏览器内部属性的短名。**

**② `input` 事件委托收不到动态插入的滑块**
`document.addEventListener('input', ...)` 对 `render()` 后新插入的 `<input type=range>` 不触发
（实测 `cfg.width` 一直是 330）。改成 `bindSliders()` 里直接 `el.oninput = function(){...}`，
**并且必须在 `$('#root').innerHTML = ...` 之后调用**（元素这时才存在）。

**③ 补丁脚本 `raw.replace(old, new + new)` 把函数插了两遍**
`settingsWidgetHtml` 在 index.html 里出现两次 → `node --check` 报 `Unexpected token 'function'`。
另外同一批补丁里 `raw.replace(anchor, ins + anchor)` 若 anchor 写成函数首行
（`function settingsStoreHtml(){`），会把函数头一起吞掉，报 `Unexpected token 'function'` 在同一位置。
**教训：整段替换的 anchor 要包含被替换内容本身，别用"下一行的开头"当下锚点；
写完立刻 `node --check`，并且事后 grep 一次函数名确认只有一份。**

#### 主界面入口（用户抱怨"没有开启的按键"）
加了三处，都走同一个 `data-action="widget-toggle-quick"`：
- 顶栏右上 `.icon-btn`（`◱`），在月亮图标左边
- 侧栏底部 `.side-wgt`（在版本号上方）
- 保留「我的 → 桌面组件」弹窗入口

`widgetSync()` 负责同步这三处的**点亮状态**（`enabled` 时加 `.on` class 变主色），
并在 `init()` 里调一次。浏览器环境下没有 `muanAPI`，三处都降级成明确提示（不是静默失效）。
`widget-toggle-quick` 的语义：没开就开；**已开则直接打开设置弹窗**（少点一次）。

#### 回归（沙箱 8770 端口）
- 组件：7 模块默认渲染 → 勾选生效（关 hot+lit 后剩 5 个）→ 学习预设生效 → 顺序 ↑↓ PASS
  → 宽度/贴边/密度落盘（`w=420 anchor=left density=roomy`）→ 全关出空态引导 → 向导按钮可点 → 全开恢复
- 13 档窗口落点 BAD=0
- 主工作台：15 视图全 ok、ovf=0、0 错误；239 个 data-action 白名单全覆盖；桌面端 apps 隐藏 PASS
- 截图验过：模块页 / 顺序页 / 尺寸页 / 空态 / 窄条 / 宽板 / 深色 / 只留 3 个模块

#### 一个测试环境的坑
`Agent` 里用 CDP 点元素时，**先用 `Emulation.setDeviceMetricsOverride` 固定视口**，
否则 `getBoundingClientRect()` 可能给出视口外坐标（实测 x=470 而窗口只有 400 宽），
`Input.dispatchMouseEvent` 打空、误判成"按钮没反应"。
排查这类"点了没反应"时，**先确认坐标是否在视口内**，再怀疑代码。

### 10.27 「仅桌面应用可用」——四个 Electron 侧真 bug（2026-10-06 晚）

用户报：主界面里组件开关提示「**仅桌面应用可用**」——明明就是桌面应用。

**根因：preload 只挂给了组件窗口，主窗口没挂。** 主窗口里 `window.muanAPI` 是 `undefined`
→ `widgetAvailable()` 返回 false → 全部入口静默降级成"仅桌面应用可用"。

**为什么上一轮没发现**：上一次回归是在**浏览器**里跑的，那里 `muanAPI` 本来就不存在，
"仅桌面应用可用"看起来像**正确的降级行为**——我在测试里还把它当成 PASS 记了下来。
**教训：涉及 Electron 能力（preload / IPC / 窗口）的改动，必须真在 electron 里验一次，
浏览器里的"降级正常"不等于桌面端可用。**

#### 四个 bug

1. **主窗口没挂 preload**。修法：主窗口和组件窗口**共用一份 `preload.js`**
   （删掉原来的 `widget-preload.js`）。共用而不是各写一份的理由：这个项目多次因
   「两处逻辑漏改一处」出 bug，API 面单一来源最省心。

2. **`widgetSync()` 开头 `if(!b) return` 早退**。`#wgtBtn` 只存在于「我的 → 桌面组件」弹窗里，
   而顶栏/侧栏两个快捷入口在弹窗外 → 弹窗没开时函数直接返回 → **那两个入口的状态永远不更新**
   （按钮一直显示"开启桌面组件"，即使组件已经开着）。
   修法：所有元素查询都允许 null，逐项 `if(x){...}`，不要用「第一个元素不存在就整体 return」。

3. **`muan:state-changed` 只发给 `BrowserWindow.getAllWindows()[0]`（就是主窗口自己）**
   → 主窗口 save → 通知自己 → `reloadFromServer()` → `applyTheme()` → 又通知自己……**潜在死循环**。
   修法：按 `e.sender.id` 排除发送者，只通知**其它**窗口：
   ```js
   ipcMain.on('muan:state-changed', (e) => {
     BrowserWindow.getAllWindows().forEach(w => {
       if (!w.isDestroyed() && w.webContents.id !== e.sender.id) {
         try { w.webContents.send('muan:reload-state'); } catch (err) {}
       }
     });
   });
   ```
   配套：主窗口的 `themeChanged()` 加**签名守卫**（只在 dark/color/density 真的变了才发），
   否则 `applyTheme()` 每次渲染都会发一条消息，高频且助长循环。

4. **`themeChanged()` 定义了但从来没人调用** → 改主题色组件不跟随。
   修法：在 `applyTheme()` 末尾调用它。**新写的通知类函数一定要 grep 一遍调用点**，
   否则就是一个永远不生效的死函数。

#### 跨窗口通信的完整链路（本次补全）
```
主进程 ──send('muan:reload-state')──▶ preload ──▶ DOM CustomEvent('muan-reload') ──▶ index.html reloadFromServer()
主进程 ──send('muan:widget-state')──▶ preload ──▶ DOM 事件('muan-widget-state') ──▶ widgetSync()
主进程 ──send('muan:goto')────────▶ preload ──▶ DOM 事件('muan-goto') ──▶ navigate(view)
主进程 ──send('muan:refresh-state')▶ preload ──▶ DOM 事件('muan-theme') ──▶ 组件重读配置
```
**页面侧只监听 DOM 事件，不碰 ipcRenderer**（contextIsolation 下本来也碰不到）。
`reloadFromServer()` 要判 `USE_API`，纯静态托管时没有 `/api/state` 可拉。

#### 在 Electron 里做 E2E 验证的正确姿势（本次跑通，很值得复用）
```bash
# 1. 沙箱目录：复制 main.js/preload.js/server.js/index.html/widget.html + data/
#    把 main.js 和 server.js 里的端口统一替换掉（如 8765→8790）
# 2. 沙箱不需要 node_modules（main.js 只 require 'electron' 和 Node 内置模块），
#    用项目自己的 electron 二进制跑沙箱目录即可：
env -u ELECTRON_RUN_AS_NODE <proj>/node_modules/electron/dist/electron.exe <sandbox> \
  --remote-debugging-port=9260 --disable-gpu --no-sandbox --disable-software-rasterizer
# 3. 然后 CDP 连 http://127.0.0.1:9260/json/list，会列出**两个** page target：
#    http://localhost:8790/ （主窗口） 和 .../widget.html （组件窗口）
```
- **必须加 `--disable-gpu`**：沙箱里 GPU 进程起不来，
  不加会 `FATAL: GPU process isn't usable. Goodbye.` 直接崩（这是沙箱限制，用户机器上正常）
- 沙箱不需要改 `main.js` 的 preload 路径 —— 用相对 `path.join(ROOT, 'preload.js')` 时天然跟随沙箱
- **`state` / `cfgOpen` 这类顶层 `let` 在 CDP eval 里读不到**（`ReferenceError: state is not defined`），
  但 `function` 声明会挂到 window（`navigate('time')` 可以直接调）。
  断言要用 **DOM 读数**（读 `#detail` 的 innerText 里的计数），不要读内部变量。
- 跨窗口链路验证方式（很有用）：主窗口 `navigate('time')` 读「N 项」→ 组件里点 `[data-done]`
  → 等 3 秒 → 同时断言 **DB 文件里未完成数 -1** 和 **主窗口 DOM 里的数字也变了**。
  实测：`1 项 → 0 项`、`PASS（已落盘）`。

#### 回归结果
- 主窗口：`typeof window.muanAPI === 'object'`、8 个方法齐全、侧栏显示「桌面组件 · 已开启」、
  顶栏 class 带 `on`
- 组件窗口：点 ⚙ 开设置面板 —— `element.click()` 3/3 PASS、CDP 真实鼠标 2/2 PASS
  （`btnCfg` 的 `webkitAppRegion = no-drag`，在 `.bar` 的 drag 区里能正常收到点击）
- 跨窗口：组件勾待办 → DB 落盘 + 主窗口数字同步变化，主窗口 0 渲染错误
- 用户真实库全程未被写入（沙箱是副本，验证后核对 `todos=9 / 未完成=2` 与开始时一致）

### 10.28 窗口层级：组件该「在桌面之上，但不挡软件」（2026-10-06 晚）

用户要求：组件在桌面之上，但**打开软件后不应挡住软件界面**。

**原实现错了**：`alwaysOnTop: true` + `setAlwaysOnTop(true,'screen-saver')` —— 组件会一直浮在最前面，
切到 Word / 浏览器它照样盖在上面，这跟"桌面组件"的定位是矛盾的。

**Electron 的可用手段（先查清楚再动手）**：
- 有的：`setAlwaysOnTop(flag, level)`、`moveTop()`、`moveAbove()`（macOS）
- **没有**：`moveBottom()` / `moveBelow()` —— 查 `node_modules/electron/electron.d.ts` 确认过
- 要真正"钉死在桌面层"（Rainmeter 那种 On-desktop）必须把窗口 `SetParent` 到 Explorer 的 **WorkerW**，
  那是 Win32 原生调用，Electron 无对等 API → 会引入原生依赖，**不值得**（用户要的两条普通窗口已满足）

#### 实现：两档 zMode
```js
const Z_MODES = ['desktop', 'float'];
function normZMode(m){ return Z_MODES.indexOf(m) >= 0 ? m : 'desktop'; }
function applyWidgetZMode(mode){
  const m = normZMode(mode || readWidgetCfg().zMode);
  if (m === 'float') widgetWin.setAlwaysOnTop(true, 'normal');
  else               widgetWin.setAlwaysOnTop(false);   // ← 默认：普通窗口
  widgetWin.setSkipTaskbar(true);
}
```
- **默认 `'desktop'`**：普通窗口，浮在桌面之上、被所有软件窗口盖住
- `'float'`：`setAlwaysOnTop(true,'normal')`，浮在普通窗口之上，全屏应用仍能盖住
- 构造函数里 `alwaysOnTop` 也要跟着配置走（否则构造时置顶、后面 setAlwaysOnTop(false) 也没用——
  实测构造参数会覆盖，必须在构造时就给对）
- 配置存 `data/widget.json` 的 `zMode`，**老配置文件没有这个键时要能兜底成 'desktop'**（`normZMode(undefined)` → 'desktop'）

#### 验证的小技巧：让 IPC 回报**真实**窗口状态
只看配置值不够（配置改了但没落到窗口上是最容易犯的错）。`muan:widget-get` 里加：
```js
alwaysOnTop: !!(widgetWin && !widgetWin.isDestroyed() && widgetWin.isAlwaysOnTop()),
visible:     !!(widgetWin && !widgetWin.isDestroyed() && widgetWin.isVisible())
```
实测：默认 `zMode=desktop / alwaysOnTop=false`；切 float → `alwaysOnTop=true`；切回 → `false`。三次切换 3/3 PASS。

#### 已知取舍（要跟用户说清楚，不要假装完美）
「贴桌面」实际是**普通窗口**，效果上满足"在桌面之上、不挡软件"，但按 `Win+D`（显示桌面）会跟着最小化。

#### 沙箱测试时撞到的新情况：单实例锁
用户**正在运行木案**时，我再起沙箱 Electron 会**立刻退出**（`app.requestSingleInstanceLock()` 返回 false
→ `app.quit()`），日志里只有一行"木案启动"、没有后续，很容易误判成崩溃。
**解法：给沙箱加独立的 `--user-data-dir=<sandbox>/udata`**，单实例锁就分开了。
另外必须**确认用户的 8765 还在跑**，别把自己的测试当成用户的实例。
（另：`main.js` 里 `app.setName('木案')`，所以单实例锁是按这个名字+userData 算的。）

### 10.29 布局引擎：自由放大 + 自动重排（2026-10-06 晚）

用户要求：自己能放大某个/某几个组件，木案**自动调节布局关系**，整体页面保持**整齐、整洁、干净**。

问了三个问题后用户的选择：① 窄=单列纵向、宽=多列格子，**按宽度自动切换** ② 窗口上限放宽到 **1000px**
③ 挤不下时**自动压缩、都还在**（不滚动）。

#### 核心设计判断（这步想错就会返工）
**必须用严格网格 + 行高自适应，不能用 flex 按比例分配高度。**
flex 分高度会让各列卡片高低不齐，看着乱；网格能让所有卡片严格对齐。
"放大"的实现不是改卡片高度，而是**改它占几行**：
```
行高 rowH = 可用高度 ÷ 总行数
放大一张卡 → rowspan 增大 → 总行数增加 → rowH 变小 → 其他卡自动压缩
```
实测（330px 单列、7 模块）：文献库 中→特大，它 69→128px，其他 69→61px，**总溢出 0**。数学上总高守恒，
所以"放大"必然是"从别人那里拿"，这正是用户要的"自动压缩让都还在"。

#### 尺寸模型
- `w` 列跨度：`1` / `2` / `0`（=整行，渲染时展开成当前列数）
- `h` 高度档：`s`=1 / `m`=2 / `l`=3 / `xl`=4 行
- 存 `cfg.sizes[id] = {w,h}`（localStorage），与 `cfg.modules` 分开存 → **老配置不用迁移**
- `columnsFor(w)`：`>=820` 三列 / `>=560` 两列 / 否则单列

#### `packLayout` 是纯函数 —— 先在 Node 里跑完 17 条断言再接 UI
按显示顺序首次适配装箱，`fits/occupy` 操作二维占用表，`rows` = 最大 `row+rs`。
验过的边界：单列顺序堆叠、单列 clamp 列跨度、双列并排、整行卡另起一行、**缝隙被自动填充**、
三列补缝、**任意两卡不重叠**（cols 1/2/3 都验）、列数切换、行高自适应的放大/压缩/不溢出。
**这是本次最省时间的一步**：算法错误在 UI 里极难定位，在纯函数里一眼看出。

#### 三个真 bug
1. **顶栏不能留在网格里**。`.bar` 是 `#root` 的子元素，被当成一个 `grid-column:1/-1` 的网格项，
   跟卡片抢行、还占用 `rowh` 的高度 → 行高算出的值和实际占用对不上，**多列时溢出 16~42px**。
   修法：加 `#wrap` > `#head` + `#root` 两层；顶栏/设置面板放 `#head`，`#root` 只装卡片。
   **顺带一个更大的好处**：`#root` 变 `flex:1` 后可以直接 `量 clientHeight`，
   不用再「估顶栏 38px、估设置面板 300px」——**估算一定会偏，能测就别估**。
2. **尺寸按钮必须排在 `data-fold` 分支之前**。⤢ 在标题行里，先让 fold 分支抢到就会连带把卡片折叠。
3. **卡片压扁后底部露半截字**。加 `-webkit-mask-image: linear-gradient(...)` 做底部渐隐，
   变成"还有更多"的暗示；内容没超出时遮罩落在空白处，不影响观感；
   `.bd:focus-within` 时去掉遮罩，否则输入框被吃掉一块。

#### 设置项落位
- **单张卡的尺寸放在卡片自己身上**（标题行右侧 ⤢），不塞进设置面板 —— 用户说的是"放大这个"，
  操作对象就该是那张卡。同时只开一个面板（`szOpenId`）。
- 设置面板「尺寸位置」页放全局的：宽度（260–1000）、高度（380–1100）、密度、贴边、层级 + 4 个预设（窄条/双列/三列/全部恢复默认）。
- **宽度上限 460→1000** 要同步三处：`widget.html` 的 `wRange`、`main.js` 的 `WIDGET_W_MAX`、预设按钮。
- 窗口高度要真的改窗口：`writeCfg()` 里把 `height` 一起送 `applyBounds`，
  `applyWidgetBounds` 顺手把收到的字段持久化到 `data/widget.json`（下次启动按这套重建）。

#### 窗口尺寸变化要重排
列数随宽度切换、行高随高度重算，所以改窗口必须重新布局。
用 **`ResizeObserver` 观察 `documentElement`** + `window.resize` 双保险：
Electron 里改窗口大小不一定触发 `resize` 事件。加 80ms 防抖 + 尺寸没变就不重排（否则自己触发自己）。

#### 回归（沙箱 8810 浏览器 + 8820 Electron）
- 浏览器：单列/双列/三列/整行/极端全特大 —— **BAD=0，0 运行时错误**，全部 `over=0`（无滚动）
- Electron：`muanAPI` 正常、组件窗口起、默认单列 rowh=30.37 溢出 0、
  点 ⤢ 弹面板且**不连带折叠**、点「特大」69→128 其他 69→60、
  **拉宽到 620 经主进程真实改窗口后自动双列**、900 自动三列、尺寸写入 localStorage 持久化
- 用户真实库全程未被写入；用户当时正在运行木案，独立 `--user-data-dir` 避开单实例锁

#### 要跟用户讲清的取舍
模块顺序固定 + 尺寸各异 → **较短的那一列底部必然留白**。这是网格的正常现象（Grafana 同）。
不要假装能做到"永远填满"——除非打乱用户排的顺序，那更糟。

### 10.30 全视平铺 + 浮层面板 + 「点了没反应」的根因（2026-10-06 深夜）

用户报两件事：① 点「贴桌面」无效，还是浮于软件之上 ② 要能切换成**铺满桌面的全视平铺**，不只是滑动的窄条。

#### 先说最重要的：「点了没反应」的真相
**不是代码 bug，是木案主进程没重启。** 证据链（值得学）：
`main.js` 改动时间 19:08 > `data/widget.json` 最后写入时间 19:04 → 用户操作时磁盘上的 main.js 还是旧版。
**前端（widget.html）每次开组件都重新读文件，主进程是常驻的** —— 所以界面是新的、后台能力是旧的，
点击走 `ipcRenderer.invoke` 到不存在的 handler → **静默失败**，用户只看到"点了没用"。

**修法（两手都做）**：
1. **主进程能力版本号**：`main.js` 里 `const WIDGET_MAIN_BUILD = 5`，
   通过 `muan:widget-get` 返回；`widget.html` 里 `MAIN_BUILD_EXPECT = 5`。
   `checkBuild()` 在不一致时点亮顶部黄条：「组件界面已更新，但木案主程序还是旧版…请完全退出木案后重启」。
   **旧主进程返回的对象没有 build 字段 → 判断要写成 `build < EXPECT`（undefined 视为 0），不能写 `!==`**。
2. **`writeCfg()` 的 IPC 调用要 `.catch`**：以前缺 catch，handler 不存在时 Promise 静默 reject。
   现在 catch 里检查 `missingCaps()` 并写进 banner。

**通用规律：只要一份代码分「常驻进程」和「每次重载的页面」两部分，就必须有版本校验 + 显性提示。**

#### 全视平铺（layout: 'dock' | 'full'）
- **`widgetBounds(opt)` 必须用 `disp.workArea`（带 x/y 偏移），不能用 `workAreaSize`**。
  任务栏在左侧时工作区左上角不是 (0,0)。全视模式：
  `{x: wa.x+m, y: wa.y+m, w: wa.width-2m, h: wa.height-2m}`（m = margin 0–80）
- 全视下**跳过宽度 clamp**（WIDGET_W_MAX=1000 会把 1920 屏截成 1000）
- 全视下 `setResizable(false)`（尺寸由屏幕决定，不该被拖拽改）
- `screen.on('display-metrics-changed')` → `applyWidgetBounds({})` 重算（分辨率/缩放/任务栏变化）
- 列数：`columnsFor(w, layout)` —— dock 走固定阈值（560/820 → 1/2/3 列）；
  **full 按宽度自适应**：`floor((w+8)/(300+8))`，clamp 到 1–6 列
- 行高上限按模式分：`ROW_MAX = isFull ? 320 : 180`（1080p 全视下 180 会把下方空一大片）
- 实测（1440×900，DPR ≈ 1.14）：全视窗口物理 1400×860 @21,21 = 工作区逻辑 1264−2×18 ✓；cols=4、over=0、overlap=0

#### 设置面板改成**浮层**（真 bug）
现象：打开设置面板后 `root` 从 614px 掉到 **111px**，行高跌到下限 20px、内容溢出 440px。
**看上去像布局引擎坏了，其实是面板在 `#head` 里占位。**
修法：`#wrap` 加 `position:relative`，新增 `#panel` 容器
（`position:absolute; left/right/top/bottom:2px; z-index:20; pointer-events:none`），
面板渲染进 `#panel`、面板自身 `pointer-events:auto`；`#head{position:relative;z-index:30}` 保证顶栏在上面。
实测：开面板前后 `rootH` 都是 614，`headH` 保持 40。**面板内容自己滚动**（`.cfgcard>.bd{flex:1;min-height:0;overflow-y:auto}`）。

#### 「对齐高度」按钮（应对网格的必然空洞）
严格网格 + 卡片高度档不齐（2 行 / 3 行混排）→ 装箱**必然**留空洞。
`data-size-preset="align"`：把所有卡 `h` 统一为 `'m'`，**只改高度不动宽度**（跨列是用户有意为之）。
实测（全视 4 列、7 模块）：总行数 6→4、空格 8→**1**。

#### 沙箱验证踩的三个大坑（这次绕了很久，务必照做）
1. **`--user-data-dir` 是生效的，但 CDP 调试端口会撞车。**
   我先后起了两个沙箱实例（ud / ud2），**都用 `--remote-debugging-port=9290`** →
   第二个绑定失败，**我连的一直是第一个（旧代码）实例**，于是看到"改了没生效"，
   一度误判成 Chromium 缓存问题（其实 server.js 早有 `Cache-Control: no-store`，路由用 `new URL()` 解析、带 query 安全）。
   **规矩：每个沙箱实例用不同的调试端口。**
2. **判断"连的到底是哪个实例"**：读页面 `location.href`（端口）+ 一个只有新代码才有的 DOM 节点
   （如 `!!document.getElementById('panel')`）。不一致就是连错了。
3. **TaskStop 只杀 bash 任务，Electron/node 子进程会活下来**，还会占着端口和窗口。
   清理要用 PowerShell 按命令行过滤后 Stop-Process -Force（过滤条件用 `Temp\<沙箱名>`）。
   注意两点：① 沙箱的 electron 用的是**用户项目的二进制**，命令行里也含 `2026-08-01-22-38-19`，
   不能靠这个字符串区分——**要靠 `Temp\<沙箱名>` 区分**；② 用户自己的程序（如 MiPCAudio.exe）也在 88xx 上监听，别误杀。
   最后用 netstat 确认 88xx 全部释放。

#### 本轮验证结果
- 组件：`build=5 / layout=dock / alwaysOnTop=false`；黄条为空；dock 下 cols=1、rowh=30.6、over=0、overlap=0
- 浮层：开面板前后 `rootH` 均 614、`headH` 40、面板在 `#panel` 内
- 全视：窗口物理 1400×860 = 工作区逻辑 1264−36；cols=4、over=0、overlap=0；边距 40 → 物理缩到 1350×810 @46,46 ✓
- 层级（读真实 `WS_EX_TOPMOST`，不靠 `isAlwaysOnTop()`）：desktop→False、float→True、切回→False
- 主工作台 15 视图 ALL PASS、ovf=0、0 错误；侧栏「桌面组件 · 已开启」、顶栏按钮带 `on`
- `data/widget.json` 正确持久化：`{width:330, margin:18, density:normal, layout:full, zMode:desktop}`
- 用户真实库 `data/muan.db.json` 时间戳全程未变（01:26）

### 10.31 全视宽度可调 + 主题色跟随 + 去掉提醒条（2026-10-06 更晚）

用户三点：① 全视平铺也要能调宽度 ② 颜色要跟随木案主题色 ③ 不要黄条提醒。

#### ① 全视平铺的宽度用**百分比**
- 新增 `cfg.fullPct`：40–100，默认 100（铺满）。**不复用 `width`（px）** ——
  贴边条要的是"330px 这种固定宽度"，全视要的是"占屏幕几成"，换分辨率不用重调。
- 横向位置复用 `anchor`：`full` 分支里按 `left` / `center` / 其他→右 判断
  （贴边条那六档也能用，`top-right` 含 `right`）。
- `widgetBounds` 的 full 分支：`w = (wa.width - 2m) * pct/100`，`pct>=100` 时忽略横向位置。
- 实测（1440×900）：100% → 窗口 1400×860 铺满；55% 居中 → 770 @337（左 337 / 右 333）；
  40% 靠左 → 560 @21。全部精确。
- **持久化字段列表要同步加 `fullPct`**（`applyWidgetBounds` 里那个数组）。

#### ② 主题色：只换 accent 远远不够
原实现里 blue/ochre/violet 三套**只改了 `--accent` 系**，`--card` / `--card-line` / `--shadow`
仍是绿调硬编码 → 切到蓝/赭/紫主题时卡片还是米白偏绿，**看起来像"没跟随主题"**。
修法：三套浅色 + 三套深色全部补齐 `--card` / `--card-hi` / `--card-line` / `--shadow`，
色值取自木案同名主题的 `--mist` / `--page`。
**验证方式**：读 `getComputedStyle(documentElement).getPropertyValue('--card')`，四套必须各不相同。
注意：改主题只能用 `state.settings.color=...; render()`；
直接 `setAttribute('data-color', ...)` 会被 `applyTheme()` 覆盖回去。

#### ③ 提醒条改角标
黄条（`.warnbar`）太抢眼、又占桌面，用户要求去掉。改成：
`#btnCfg` 上加 `alert` class → `.icobtn.alert::after` 一个小圆点（6px，`var(--warn)`），
`title` 里带简短原因，完整文字放设置面板「说明」页顶部一行。
实测：`head` 高度保持 40px（黄条时代是 643px），DOM 里 `.warnbar` 数量 0。

#### ④ 两个真 bug（都是这轮踩的）

**`new ResizeObserver(fn).observe(el)` —— observer 没有保持引用，会被 GC。**
现象：改完设置后窗口尺寸确实变了（innerWidth 841→331），但**列数永远停在旧值**。
判据：页面里的 `_lastW` 还停在旧宽度 —— 说明回调从未触发。
修法：`_ro = new ResizeObserver(fn); _ro.observe(el);`。

**`fire()` 在「跳过重排」分支里更新了 `_lastW`。**
为了实现"用户拖滑块时不重排"，写了：
```js
if(w===_lastW && h===_lastH) return;
_lastW=w; _lastH=h;                        // ← 错在这里
if(Date.now()-_lastWriteTs < 600) return;  // 用户正在拖
scheduleRelayout(90);
```
拖完之后轮询发现 `w===_lastW` → 直接 return → **永远不会补这次的布局**。
修法：把 `_lastW/_lastH` 的更新**放在跳过判断之后**。

#### ⑤ 尺寸监听要三层（单靠任何一层实测都不够）
```
① ResizeObserver（保持引用）—— 但 frame:false + transparent 的 Electron 窗口不一定触发
② window resize            —— 同上，实测不触发
③ 200ms 轮询比较 clientWidth/clientHeight —— 兜底，开销可忽略
```
另外用 `_lastWriteTs`（writeCfg 时打点）在用户拖动期间**暂停**重排，
否则 `render()` 会重建 DOM 把拖动打断；停手 600ms 后由轮询补上。

#### ⑥ ⚠️ `setResizable(false)` 会锁死窗口尺寸
原来在全视模式下 `setResizable(false)`（意图：别让鼠标拖拽改掉尺寸）。
实测副作用严重：**之后 `setBounds` 改不动尺寸** ——
表现为"宽度滑块拖了没反应"、"切回贴边条后窗口还是宽的"，而且**不报任何错**，
`applyBounds` 照样返回 `true`。排查了很久。
**结论：不要用 `setResizable(false)` 去防止尺寸被改；改为允许拖拽，下次设值时自动归位。**

#### ⑦ 沙箱被用户误操作的现实
沙箱 Electron 的窗口是**可见**的，用户会以为是自己的窗口去点、甚至关掉它。
实测出现：主窗口的 CDP target 消失（被关掉）、`cfg.fullPct` 被改成 45、`zMode` 变成 float。
**对策**：测试要快；每次操作后立即读回；发现异常值先怀疑"是不是被外部改了"，
不要在"自己代码的 bug"上钻牛角尖。

#### 本轮验证
- 列数自动跟随（不手动 render）：330px→cols=1、620px→cols=2、900px→cols=3、缩回 330→cols=1，
  四次 `over=0` 全部无溢出
- 全视宽度三档落点精确；四套主题 `--card`/`--card-line` 互不相同；深色同样
- `.warnbar` 彻底从 DOM 和 CSS 中移除；banner 非空时 ⚙ 带 `alert`、head 高度仍 40
- 用户真实库 `muan.db.json` 时间戳未变（01:26）

---

### 10.32 「双击木案没反应」= 主窗口关掉之后的死路（2026-10-06 十一版）

**症状**：用户报"启动延迟"。实际是双击启动器后屏幕上什么都不会发生。

#### 先量再改（量出来的数据否掉了三个猜测）

| 环节 | 实测 |
|---|---|
| `node server.js` spawn → `/api/health` 返回 200 | **55 ms**（三次：55 / 57 / 53） |
| 探测一个没人监听的端口 | **1 ms**（1.2s 只是理论最坏值，别按它估） |
| Electron spawn → `main.js` 首行执行 | ~117 ms |
| → `whenReady` | ~175 ms |
| → `BrowserWindow` 创建 + `loadURL` | ~222 ms |
| → `did-finish-load` | ~521 ms |
| → `[data-view]` 出现（界面真的能点了） | **~527 ms** |

猜过的三个原因全错：225MB 未打包 electron 冷启动慢 / 服务探测"最多等 15 秒" / 端口扫描 20×1.2s。
**规矩：说启动慢，先打点量，不要按代码里的超时数字估。**

#### 根因 ①：`getAllWindows()[0]` 猜窗口身份，猜错了就没人管

1. 主窗口被关掉、**组件窗口还在 → `window-all-closed` 不触发 → 应用不退出**（这是"组件常驻"的设计）。
2. 再双击启动器：新进程在 `main.js` 开头就 `writeFileSync(LOG_FILE, ...)` **覆盖了 muan.log**，
   随后 `requestSingleInstanceLock()` 拿不到锁 → `app.quit()`。
   → 日志只剩一行「木案启动」，**诊断证据被自己抹掉**（本轮排查被它误导两次）。
3. 老进程收到 `second-instance` → `BrowserWindow.getAllWindows()[0]` → **拿到的是组件窗口** →
   `restore()+focus()` 一个 `skipTaskbar` 的桌面层小挂件 → 屏幕上什么都没有。
4. 同一个 `[0]` 写法还在 `muan:open-main`（组件里"打开木案"那一端）→ 打到自己 →
   **无托盘图标、无重建路径 → 死路**：除了杀进程，没有任何办法把主窗口叫回来。

**怎么判断当前是不是这个状态**：`tasklist /V` 看**主进程那行的窗口标题**——
显示「木案 · 桌面组件」就说明主窗口已经没了。
（PowerShell 的 `MainWindowTitle` 在这里全为空，读不到，别用它下结论。）

#### 修法

- `main.js` 加 `let mainWin = null`（**显式引用，永不再用 `[0]` 猜**）+ `ensureMainWindow()`：
  活着就 restore/show/focus，`isDestroyed()` 就重建，返回 `{win, created}`。
- 三条路统一走它：`second-instance` / `app.on('activate')` / `muan:open-main`。
- `createWindow()` 开头加复用保护：已有活窗口直接返回，绝不开第二个主窗口。
- **日志覆盖挪到拿到单实例锁之后**；拿不到锁时只 `append` 一行说明，不覆盖上一轮。
- 组件顶栏加「木」按钮（`#btnMain`）→ `muanAPI.openMain('')`：
  组件是主窗口关掉后唯一还在的东西，恢复入口必须长在它身上。
- `muan:open-main` 的跳转通知要发两次：新窗口的页面 `init()` 里有 `await`、监听器挂得晚，
  `did-finish-load` 那一刻发出去可能没人接（页面侧对同一视图重复跳转是幂等的）。
- `WIDGET_MAIN_BUILD` 5→6、widget 的 `MAIN_BUILD_EXPECT` 同步 5→6，走已有的 ⚙ 角标提示机制。

#### 启动链路提速（顺带，只值 ~200ms）

`startServer(cb)` 改成 `startServer()` 返回 Promise，**spawn 不再等 `whenReady`**（原来串行等两段）。
⚠️ **不能改成"先建窗、服务好了再让页面去拉数据"**：页面 `init()` 的 `detectLocalServer()` 一旦失败就判
`USE_API=false` → 去读浏览器 localStorage → **空白工作台，且之后的保存会写进 localStorage 而不是
`data/muan.db.json`**。所以"窗口内容必须先有服务"这条不能松，只能缩短等待本身。
另：`spawn` 失败必须 `log()`（原来只 `console.error`，日志里看不到，等于静默）。

#### 验证方法（不装 ws 也能做一半）

Electron 的 CDP **HTTP** 端点就够：
- `GET /json/list` → 拿 page target 列表；**用 URL 含不含 `widget.html` 区分主窗口与组件**
- `GET /json/close/<targetId>` → 关掉某个窗口（等价于用户点 X）

需要**点击**时才上 ws（`ws` 在 `<本机路径>`，用 `NODE_PATH` 引）。

本轮实测通过：关掉主窗口 → 只剩组件 → 再起一个实例（190ms 就退出）→ **主窗口被重建**；
点组件「木」按钮 → 主窗口重建、`[data-view]=20`、`muanAPI=object`、顶栏 4 个按钮无溢出。
日志同时验证：上一轮的行**没被覆盖**，只多了一行「检测到已有实例在运行」。

#### ⚠️ 沙箱隔离铁律（本轮踩到，务必照做）

**副本必须同时改两处端口**：`server.js` 的 `DEFAULT_PORT` **和 `main.js` 的 `const PORT = 8765`**。
只改前者的话，副本 Electron 会去探 8765 → **连上用户正在跑的真实服务**。
本轮第一版测试就中招（窗口 URL 显示 `:8765`），靠 `muan.db.json` 的 mtime 停在 01:26 +
`data/backups/` 无新增，才确认**只读、没写坏**。

另外：启动沙箱 electron 建议加 `--disable-gpu`（沙箱里 GPU 起不来会直接崩）；
`--user-data-dir` 指到沙箱内（绕开单实例锁）；
**新建 profile 在本机极慢（实测 >2 分钟才建出目录，之后一直没进展）**，复用已有 profile 是正常速度。

#### 防护（留给以后）

`widget.html` 的 `cfg.showClock` 目前没有 UI 开关，是死配置。
**若日后加"隐藏时钟"开关**：只隐藏时钟/日期文字，**不能整条 `.bar` 不渲染** ——
那条 bar 同时是拖拽区和 4 个按钮的容器，整条不渲染会连 ⚙ 和「木」一起消失，等于又造一条死路。

#### 本轮发现但未改动

- `main.js` 的 `PORT = 8765` 写死并起探：若 8765 上已有另一个木案服务，新实例会**静默连到它**
  （数据同源时无害，但进程归属混乱：退出的那个只 kill 自己的子进程）。
- `startServer` 的注释承诺"先读 `data/server.port`，再退回按端口逐个探"，
  **代码里并没有读那个文件**。

### 10.33 「打不开」的真身：无可见窗口的僵尸进程（2026-10-06 十三版）

症状：双击桌面快捷方式**完全没反应**；`muan.log` 只有一行「木案启动」或一行「检测到已有实例…退出」。

真因链（每步都有实测证据，别跳步）：

1. 主窗口被关掉、组件又被顶栏「—」隐藏 → **屏幕上什么都没有，但进程还活着**。
   `widgetWin.hide()` 不是 close，窗口仍算「在」，所以 `window-all-closed` 不会触发，进程常驻。
2. 双击启动器 → 新进程 `requestSingleInstanceLock()` 失败 → `app.quit()`；老进程收到 `second-instance`。
3. 老代码 `BrowserWindow.getAllWindows()[0]` 拿到的是**被隐藏的组件窗口**，
   `restore() + focus()` 对隐藏窗口等于什么都没做 → 屏幕上依然什么都没有。
4. 没有托盘图标、窗口只能由主进程内部代码创建 → 用户**彻底打不开**，只能杀进程。

改法（两条，缺一不可）：

- `ensureMainWindow()`：三条恢复路径（`second-instance` / `activate` / 组件顶栏「木」按钮）统一走它，
  主窗口活着就 `restore+show+focus`，已经没了就 `createWindow()` 重建。
- **不变量 `quitIfNothingVisible(why)`**：主窗口不在 &&（组件不在 **或** 被用户隐藏）→ 直接 `app.quit()`。
  **不允许存在「看不见但还活着」的状态** —— 那种状态就是上面第 4 步的死路。
  挂在三处：`win.on('closed')`、`widgetWin.on('closed')`、`ipcMain.handle('muan:widget-hide')`。
  - 关键细节：`widgetHiddenByUser` 标记必须区分「被用户藏起来」和「窗口还在加载、尚未 show」——
    两者 `isVisible()` 都是 false，混在一起会在启动那一瞬把自己杀掉。
    只在 `muan:widget-hide` 置 true，在 `createWidgetWindow()` 置 false。
  - 组件「—」按钮的 title 同步改成「隐藏组件（主窗口不在时木案会退出）」，把后果写在按钮上。

**诊断方法（比上面那条代码更容易踩）**：

- **PowerShell 的 `Get-Process.MainWindowTitle` 对隐藏窗口返回空**，会让你误判成「这个进程没有任何窗口」，
  进而推出「进程是死的」这种反向结论（本轮就差点这么写结论）。
  **`tasklist /V /FI "IMAGENAME eq electron.exe" /FO CSV`才能看到隐藏窗口的标题** ——
  这次就是靠它拿到「木案 · 桌面组件」这条决定性证据（配合 `iconv -f GBK -t UTF-8` 读中文）。
- 进程数可交叉验证：主窗口 + 组件 = **5 个** electron 进程（main / gpu / utility / 2×renderer）；
  只剩组件 = 4 个。只剩主窗口 = 4 个。
- 拿不准时再看两个旁证：`data/widget.json` 的 `enabled`、`muan.log` 里有没有「组件层级 = desktop」
  （这行说明组件窗口真的被建出来了）。

**验证**（`.etest/run.js`，17 项断言全过；真实 Electron + CDP 驱动，不是看代码推断）：

- 沙箱要点与 §10.32 相同（端口**两处**都要改、独立 `--user-data-dir`、env 里必须删 `ELECTRON_RUN_AS_NODE`），另加两条：
  - **新建 Chromium profile 在本机会卡 2 分钟以上**：直接把真实 profile 复制进沙箱（34MB，秒级），
    复制后**必须删掉 `Singleton*` / `lockfile` / `DevToolsActivePort`**，否则新实例认为已有实例在跑。
  - 后台 shell 里 **`node` 不在 PATH**（退出码 127），要用绝对路径 `~/.workbuddy/binaries/node/versions/<ver>/node.exe`。
- 驱动手法：关主窗口用 CDP `Target.closeTarget`（连 browser 级 ws，从 `/json/version` 取）；
  点组件按钮用页面内 `document.getElementById('btnHide').click()`（真实事件冒泡到委托处理器）。
- 「端口是否被孤儿占用」别用 netstat：直接 `net.createServer().listen()` 试绑定，少一层不确定。
- 断言矩阵（按故障链顺序）：**T1** 冷启动不误杀 → **T2** 主窗口关 + 组件可见仍驻留 →
  **T3** 隐藏组件后 12 秒内退出且数据服务子进程一并结束 → **T4** 重启正常 →
  **T5** 驻留状态下再双击：主窗口被重建、新进程自己退出、主窗口只有一个、重建出来的页面导航项 20 个。

- **收尾要在真实实例上按用户动作复验一次**（只读，不改数据）：主窗口关掉、只剩组件时，
  用快捷方式那条路启动（`wscript start_muan.vbs`，等价于用户双击），看两处即可：
  electron 进程数 **4 → 5**、主进程窗口标题从「木案 · 桌面组件」变「木案 · 个人工作台」；
  且 `muan.log` 出现「重建主窗口」+「检测到已有实例在运行（本轮不覆盖日志）」，
  **上一轮的日志行仍在**（这就是 §10.32 那条日志覆盖修复的现场证明）。

### 10.34 桌面组件十四版：编辑能力 + 铺满对齐 + 几何持久化 + 时事热点（2026-10-07）

用户一次给了五条：组件要有编辑能力、布局要铺满窗格且自动伸缩对齐、记住上次调整、一打开就贴桌面、
设置里废话删掉。中途又撤回了「热点只抓抖音」这条。

#### 1. 编辑能力：靠 `data-action` 委托，不需要新机制

组件里已有的全局点击委托（`[data-action]`）+ 行内编辑框就够了，本轮只是把四条链路补齐：

| 模块 | 动作前缀 | 说明 |
|---|---|---|
| 待办 | `todo-added` / `todo-ed` / `todo-save` / `todo-del` / `todo-cancel` | 点行内文字进编辑态 |
| 灵感 | `ins-ed` / `ins-save` / `ins-del` | 同上 |
| 热点 | `hotcat` / `hotref` | 切平台、手动重抓 |
| 文献 / 课程 | `open-main` | 组件里只读，点底部链接回主窗口改 |

**两条静默失效的坑**（都不会报错）：

- **委托分支的先后顺序**：`data-todo-ed/save/del/cancel` 这些分支必须排在 `[data-todo]` 之前。
  写反了 → 点编辑按钮被当成"点卡片"，直接跳走了。
- **行内编辑框没有 `id`**：回车判断只能用 `hasAttribute('data-todo-in')` / `hasAttribute('data-ins-in')`，
  不能用 `getElementById`。

另外 `saveTodoEdit(id)` 里有一个**"没改就不写盘"**的短路：

```js
if(!txt || !t0 || t0.title===txt){ render(); return; }
```

没它的话，用户点一下编辑再失焦 = 一次无意义写盘 + 一次列表重排闪烁。

#### 2. 布局铺满：`packLayout` 保证每行满、列边界对齐

`packLayout(items, cols)` 是个**纯函数**：按显示顺序首次适配装箱，**每行最后一张卡吃掉剩余列**。
结果每行的列宽之和恒等于 `cols`，所以任何两张卡的四条竖边都在同一组网格线上 —— 这就是用户说的"对齐"。

`render()` 再把可用高度**按比例分完**：`packed.spans` 给出每行的行高档，剩余空间按比例摊到各行，
**不设行高上限**（贴边条、全视平铺各自留 `ROW_MIN` 兜底）。

> **`cardBox` 的 grid 定位只写起始行、绝不写 `span`**：
> ```js
> grid-column:(col+1) / span cs;  grid-row:(row+1);
> ```
> 行高已由 `rootEl.style.gridTemplateRows` 显式指定、同一行所有卡共用那一档。
> 再写 `grid-row: span rs` 会让卡片跨到下一行、盖住别的卡 —— 本轮一度这么改过，截图核对后立即回退。

`columnsFor(w, layout)`：`dock` 固定三档（<260 → 1 列，<560 → 2 列，否则 3 列），`full` 按宽度自适应最多 6 列。

#### 3. 窗口几何持久化：`data/widget.json` 的 `geom`

`main.js` 监听组件窗口的 `moved` / `resized` → 防抖 → 落盘 `{x,y,w,h}`。
启动时优先按 `geom` 恢复，并用 `geomOnScreen()` 做屏内校验（显示器换了/拔了才不会把窗口丢到屏幕外）。

两个细节：`applyWidgetBounds` **空调用不移动窗口**（别在只想更新尺寸时顺手 `setBounds` 一个默认位置）；
`WIDGET_MAIN_BUILD` 从 6 升到 **7**（新增了这个主进程能力）。

#### 4. 层级固定：删掉 `zMode`

`zMode` / `applyWidgetZMode` / `Z_MODES` 全删，`alwaysOnTop: false`，
`muan:widget-get` 的返回值也不再带 `zMode`（组件侧别再去读它）。

> **为什么不留着**：用户的原话是"一打开默认贴桌面，浮于软件上方的设置选项删去，不必多此一举"。
> 留一个只影响"浮在软件上方"的开关，等于留了一个必然被设成 false 的配置项 —— 删掉比留个死配置干净。

#### 5. 时事热点：组件复用主工作台的 `/api/hot`，不另起数据源

**用户中途撤回了"热点主要抓抖音"**，原话：
> "实时热点主要抓取抖音热点，这条指令撤回，主要是想要时事热点，也就是木案工作台中的这个板块放到组件中。"

所以组件这边**一行新的抓取逻辑都不加**，直接调主工作台同一套 `server.js /api/hot`：

```js
const HOT_CATS=[['学术前沿','学术'],['微博热搜','微博'],['知乎热榜','知乎'],['抖音热点','抖音'],['小红书','小红书']];
const HOT_MIX='综合时事';
```

- **「时事」是默认栏，但它不是第六个数据源** —— 是微博/知乎/抖音各取前 5 条拼接起来、每条挂 `_from` 来源标注。
- **来源标签必须短**：抓来的类目名是「微博热搜」「抖音热点」「知乎热榜」，直接显示又长又跟栏名重复。
  抽 `hotFromLabel()` 统一裁：
  ```js
  String(k||'').replace('热搜','').replace('热点','').replace('热榜','')
    .replace('学术前沿','学术')
  ```
  （第一版漏了 `replace('热点','')`，来源显示成「抖音热点」—— 就是靠截图发现的。）
- 单平台栏**不重复标来源**（栏名已经说了是哪个平台），只有综合栏标。
- `normalizeCfg` 里补默认值，保证老配置读进来不会 `hotCat` 为空：
  ```js
  if(typeof c.hotCat!=='string' || !c.hotCat) c.hotCat='综合时事';
  ```

模块名同步改成 `{id:'hot', name:'时事热点', desc:'学术 / 微博 / 知乎 / 抖音'}`。

#### 6. 验证（`.etest/run.js`，46 项断言全绿）

断言按模块分组，覆盖：布局（贴边条 1 列 / 全视平铺 4 列各自的 `sumH==avail`、`filled`、`aligned`、
`vOverflow==0`、`hOverflow==0`、`bottomSlack<=3`）、编辑四条链路、几何落盘与重启恢复、
层级固定、时事热点页签与来源标注。

几何持久化实测：落盘 `{x:30,y:65,width:521,height:661}`，重启后宽度 526 ≈ 上次 521。

**两个本轮新踩的沙箱坑（已进 MEMORY.md）**：

- **`fs.cpSync(真实 profile, 沙箱)` 会把 Node 进程 native 崩溃**（`0xC0000409 STATUS_STACK_BUFFER_OVERRUN`），
  连 `catch` 都进不去、**零输出**。改用 `robocopy`（Windows 原生、容错好，退出码 1–7 都算成功要吞掉）。
- **CDP 测试脚本点击/修改列表项，必须按测试数据自身的 id 定位**
  （`[data-todo-ed="'+tA+'"]`）。直接写 `[data-todo-ed]` 会点中文档里**第一条 = 用户的真实数据** ——
  上一版就出现过"改名改到了别人头上，而断言只看测试条 → 全绿却掩盖了污染"。
  修法：按 id 精确点击 + 补一条**"原有数据一个字都没被改"的基线断言**（`todos=9 含测试=0 被改=0`）。
