<div align="center">
  <img src="./hero-image-1.jpg" alt="官网预览" width="600" style="border-radius: 16px; box-shadow: 0 8px 24px rgba(0,0,0,0.2);" />

  # 寧雲技术支持中心 · 官方网站

  **专注 Windows 系统定制、优化与软件部署**

  [![Cloudflare Workers](https://img.shields.io/badge/部署-Cloudflare%20Workers-F38020?logo=cloudflare&logoColor=white)](https://ningyun.icu)
  [![GitHub](https://img.shields.io/badge/仓库-NingyunTechSupport-24292E?logo=github)](https://github.com/NingyunTechSupport)
  [![单文件](https://img.shields.io/badge/结构-单文件%20HTML-DC2626)](./index.html)
</div>

---

## 项目简介

这是寧雲技术支持中心的官方宣传页，用于展示核心服务、技术栈与负责人信息，并提供在线咨询入口。

全站是**一个 `index.html`**：CSS、JavaScript、图标（内联 SVG）全部写在文件里，没有任何外部依赖、没有构建步骤，
扔到 Cloudflare Pages 就能跑。配色沿用红（品牌）/ 藏青（专业）/ 白（留白）三色体系。

### 页面板块

| # | 板块 | 锚点 | 内容 |
|---|------|------|------|
| 1 | 英雄区 | `#home` | 主标题、服务简介、三个行动按钮、信任标签、三图自动轮播 |
| 2 | 核心服务 | `#services` | 六张服务卡片（重装、OEM、美化、批量部署、正版激活、远程排障） |
| 3 | 技术栈 | `#tech` | 十项工具与技术标签 |
| 4 | 关于我们 | `#about` | 个人介绍 + 负责人照片 |
| 5 | 联系 CTA | `#contact` | 名片页入口、价目表入口、邮箱与所在城市 |
| 6 | 页脚 | — | 版权、GitHub、名片页、回到顶部 |

弹层：

- **价格弹窗**：左右滑动查看「企业微信二维码」与「服务价目表」，支持鼠标拖拽、触摸滑动、方向键、圆点与箭头。
- **图片灯箱**：点击价目表缩略图查看原图大图，`Esc` 或点击空白处关闭。

---

## 主要特性

### 响应式布局

- 三个断点：`≤780px`（移动端抽屉导航）、`≤900px`（英雄区/关于我们改单列）、`>900px`（左右分栏）。
- 卡片网格使用 `repeat(auto-fit, minmax(min(100%, 288px), 1fr))`，永远不会撑破容器。
- 全站溢出兜底 `body { overflow-x: clip }`，实测在 320 / 360 / 390 / 768 / 820 / 1024 / 1440 / 1920 宽度下
  `document.scrollWidth === window.innerWidth`，**没有横向溢出**。

### 浅色 / 深色主题

- 跟随系统 `prefers-color-scheme`，无需手动开关。
- 全部颜色走 CSS 变量（`--bg`、`--surface`、`--text`、`--border`…），深色模式下卡片、标签、弹窗同步换肤，
  不存在「白卡片 + 黑字」的割裂感。
- 浏览器地址栏颜色也会跟随（`<meta name="theme-color">` 双色声明）。

### 可访问性

- 所有可交互元素都是真实的 `<button>` / `<a>`，可键盘聚焦、可读屏朗读。
- 首次 `Tab` 出现「跳到主要内容」跳转链接。
- 导航按钮带 `aria-expanded` / `aria-controls`，抽屉关闭时 `visibility: hidden`（不会留下不可见但可聚焦的幽灵元素）。
- 弹窗：`role="dialog"` + `aria-modal`、打开时锁定滚动并把焦点移到关闭按钮、`Tab` 焦点被限制在弹窗内、
  关闭后焦点回到触发按钮、`Esc` 关闭。
- 轮播圆点使用 `aria-current` 标记当前项，并提供中文 `aria-label`。
- 统一 `:focus-visible` 焦点环，对比度满足 WCAG AA。

### 性能

- 首屏图片 `fetchpriority="high"`，其余图片 `loading="lazy"` + `decoding="async"`。
- 幻灯片容器用 `aspect-ratio: 8 / 5` 占位，**加载前后不跳动（无 CLS）**。
- 粒子动画：按屏幕宽度自适应数量（14–34 个）、适配高分屏 DPR、**切到后台标签页自动暂停**、
  系统开启「减少动态效果」时不启动。
- 尊重 `prefers-reduced-motion: reduce`：关闭所有过渡/动画、关闭轮播自动播放、不渲染粒子。
- 无外部字体、无 CDN、无第三方脚本，首屏只有 HTML + 本地图片。

### SEO / 分享

- 完整的 `description`、`keywords`、`canonical`。
- Open Graph + Twitter Card（含 `og:image`），分享到微信/群聊有缩略图。
- JSON-LD 结构化数据（`ProfessionalService`），包含服务区域、邮箱、价格区间与擅长领域。

---

## 文件结构

```
Websiteotc/
├── index.html                # 官网首页（HTML + CSS + JS + 内联 SVG 图标）
├── 404.html                  # 404 页面（Workers 的 not_found_handling 使用）
├── wrangler.jsonc            # Cloudflare Workers 部署配置
├── _headers                  # 自定义 HTTP 响应头（安全头）
├── .assetsignore             # 部署时不上传的文件清单
├── README.md                 # 本说明
├── hero-image-1.jpg          # 幻灯片图 1（首屏）
├── hero-image-2.jpg          # 幻灯片图 2
├── hero-image-3.jpg          # 幻灯片图 3
├── hero-bg.jpg               # 英雄区背景纹理
├── about-image.jpg           # 关于我们 · 负责人照片
├── enterprise-wechat-qr.jpg  # 企业微信二维码（价格弹窗第 1 页）
├── price-list.jpg            # 服务价目表（价格弹窗第 2 页 + 灯箱大图）
└── card/                     # 名片站（原独立仓库，现已并入）
    ├── index.html            # 旧入口，自动跳转到 ./ny/
    ├── ny/                   # 寧雲技术支持名片（index.html + avatar.jpg + wechat-qr.jpg）
    ├── me/                   # 个人名片（直链访问，不放入官网导航）
    └── zhh/                  # 之槐旧名片（保留在仓库中，不随官网发布）
```

访问路径：

| 页面 | 地址 |
|------|------|
| 官网首页 | `https://www.ningyun.sd.cn/` |
| 技术支持名片 | `https://www.ningyun.sd.cn/card/ny/` |
| 旧名片入口 | `/card/` → 自动跳转到 `/card/ny/` |

> 标签页图标是内联在 `<head>` 里的 SVG 齿轮，**没有** `favicon.svg` 文件，无需额外上传。
> `_headers` 和 `.assetsignore` 不会被当作静态资源对外提供，只有 `index.html` / `404.html` / 图片会真正发布出去。
> 旧的 `card.ningyun.sd.cn` 已通过 Zone 级 Redirect Rule 301 到 `/card/`，旧链接和已印出的二维码继续有效。
> `card/me/` 可通过 `https://www.ningyun.sd.cn/card/me/` 直链访问，但不会出现在官网导航中，且带 `noindex`；`card/zhh/` 已写入 `.assetsignore`，不会出现在线上官网。

---

## 本地预览

直接双击 `index.html` 即可。想更贴近线上的话，推荐用 Wrangler（它就是线上那套静态资源服务）：

```bash
npx wrangler dev        # http://localhost:8787，会读取 wrangler.jsonc / _headers
```

不想装 Node 的话，用任意静态服务器也行：

```bash
# Python
python -m http.server 8080

# Node
npx serve .
```

> 用普通静态服务器时，`_headers` 和 404 兜底不会生效，这两项只在 Workers 上跑。

---

## 自定义指南

### 1. 替换图片

保持文件名不变直接覆盖即可，建议尺寸：

| 文件 | 用途 | 建议尺寸 | 说明 |
|------|------|----------|------|
| `hero-image-1/2/3.jpg` | 轮播 | 1600×1000（8:5） | 按 8:5 裁切显示，主体请居中 |
| `hero-bg.jpg` | 英雄区背景 | 1920×1080 | 会加模糊与深色蒙版，选有质感的纹理图 |
| `about-image.jpg` | 负责人照片 | 1000×1000 | 按 **1:1** 居中裁切，人脸请放中间 |
| `enterprise-wechat-qr.jpg` | 企业微信码 | 600×600 | 正方形，白底，边距留足 |
| `price-list.jpg` | 价目表 | 1600×1330 | 文字要够大，手机上也能看清 |

> 替换后如果浏览器还显示旧图，是缓存问题，强制刷新（`Ctrl + F5`）即可。

### 2. 修改文案

在 `index.html` 中搜索关键词即可，常用位置：

| 要改的内容 | 搜索关键词 |
|-----------|-----------|
| 浏览器标题 | `<title>` |
| 分享标题/描述 | `og:title`、`og:description` |
| 英雄区主标题 | `hero-title` |
| 服务卡片 | `card__icon`（六段 `<article class="card">`） |
| 技术栈标签 | `tech__grid` |
| 关于我 | `about__copy` |
| 联系区标题 | `contact-title` |
| 页脚版权 | `All rights reserved` |

### 3. 修改链接与联系方式

所有外链都是硬编码的，改这几处就够：

| 内容 | 当前值 | 出现位置 |
|------|--------|----------|
| 邮箱 | `nypub1916@ningyun.top` | 联系区、JSON-LD |
| 名片页 | `./card/ny/`（原 `card.ningyun.sd.cn`） | 联系区按钮、页脚 |
| GitHub | `https://github.com/NingyunTechSupport` | 页脚、JSON-LD |
| 官网域名 | `https://ningyun.icu/` | `canonical`、`og:url`、`og:image`、JSON-LD |

> 换域名时记得把 `canonical` / `og:url` / `og:image` / JSON-LD 里的地址一起替换，否则分享卡片会指向旧站。

### 4. 调整配色

打开 `index.html` 顶部 `:root`，改这几个变量就能整体换肤：

```css
--brand: #DC2626;   /* 品牌红：按钮、图标、强调 */
--navy: #152238;    /* 藏青：导航、关于我们 */
--gold: #FFD24A;    /* 点缀金：英雄区高亮词 */
```

深色模式在紧随其后的 `@media (prefers-color-scheme: dark)` 里覆盖同名变量。

---

## 部署

> 本站在 Cloudflare **Workers（静态资源）** 上运行。Cloudflare 已明确：Pages 不再接受新功能投入，新项目一律走 Workers；
> Pages 本身没有下线计划，仍可用，但功能会停在原地。详见文末[「从 Pages 迁移到 Workers」](#从-pages-迁移到-workers)一节。

### 方案 A：Workers + Git 集成（推荐，日常改站就用这个）

1. 仓库里放好 `wrangler.jsonc`（本仓库已自带，见文件结构）。
2. 登录 Cloudflare → **Workers & Pages** → **Create** → **Workers** → **Connect to Git**，选中本仓库。
3. 构建设置：

   | 项目 | 填什么 |
   |------|--------|
   | Root directory | 仓库根目录就是本站 → 留空；站点在子目录 → 填 `Websiteotc` |
   | Build command | 留空（纯静态，没有构建步骤） |
   | Deploy command | `npx wrangler deploy`（默认值，不用改） |

4. 保存后首次部署完成，会得到一个 `https://<Worker 名>.<你的子域>.workers.dev` 测试地址。
5. 确认没问题后再绑自定义域名（见下方「域名切换顺序」）。

此后每次 `git push` 都会自动构建部署；**Settings → Build → Preview builds** 打开后，每个分支/PR 也有独立预览地址。

### 方案 B：本地 CLI 部署

```bash
npm i -D wrangler          # 只需一次
npx wrangler login         # 浏览器授权
npx wrangler dev           # 本地预览，http://localhost:8787
npx wrangler deploy        # 发布到生产
npx wrangler versions list # 查看历史版本
```

> 注意端口：Pages 的 `wrangler pages dev` 是 `8788`，Workers 的 `wrangler dev` 是 `8787`。

### 自定义域名怎么搬（重要，只有这一步会短暂影响线上）

先说清楚一件事：**域名是绑在 Cloudflare 项目上的，不是绑在仓库上的**。往仓库推代码不会让域名自动跟过来，
而且同一个主机名**不能同时**挂在 Pages 和 Worker 上，所以必须手动摘一次、挂一次。

#### 0. 先确认前提：域名的 NS 必须在 Cloudflare

Workers 的自定义域**只支持本账号下托管的 zone**（Pages 支持外部 DNS 用 CNAME 接入）。自查：

```bash
nslookup -type=ns ningyun.icu
```

- 返回 `xxx.ns.cloudflare.com` → 正常，继续往下走。
- 返回的是别家的 NS（阿里云 / DNSPod / 万网…）→ 必须先把域名 NS 改到 Cloudflare，
  否则 Worker 添加自定义域会直接失败。这一步要改 NS、等解析生效（几十分钟到几小时），需要提前做。

#### 1. 切换步骤

1. Worker 先部署好，用 `*.workers.dev` 地址完整验一遍（首页、价目弹窗、图片、404）。
2. 挑一个低峰时段。Pages → 项目 → **Custom domains** → 点 `ningyun.icu` 右侧的 **Remove**。
   此刻起该域名会失效（404 / 522），**紧接着做下一步**。
3. Workers → Worker → **Settings → Domains & Routes → Add → Custom domain** → 填 `ningyun.icu` → 添加。
   Cloudflare 会自动创建 DNS 记录并复用/签发证书，通常 30 秒到 2 分钟。
4. 打开首页逐项复查（重点看 HTTPS 是否正常、图片是否都加载）。

整个窗口一般 **1–3 分钟**。想更稳，可以提前给 Worker 加一条 `new.ningyun.icu` 的自定义域做灰度，
验证通过后再换主域名——主域名那 1–3 分钟省不掉，但风险已经降到几乎为零。

#### 2. `www` 怎么办

如果还在用 `www.ningyun.icu`，它也要搬，但**不要指望 `_redirects`**——官方明确不支持域名级跳转
（见 [Redirects 文档](https://developers.cloudflare.com/workers/static-assets/redirects/) 里的 "Domain-level redirects ❌"）。
正确做法是在 **zone 级别**配一条 Redirect Rule：

1. Workers → Worker → Domains & Routes → 把 `www.ningyun.icu` 也加到这个 Worker 上。
2. Cloudflare 控制台 → 你的域名 `ningyun.icu` → **Rules → Redirect Rules → Create rule**
   - 匹配：`Hostname equals www.ningyun.icu`
   - 跳转：`https://ningyun.icu/${path}`，**301**，勾选保留查询字符串
3. 这样 www 会直接 301 到主域，不经过 Worker，也不占额外请求。

> Redirect Rules 在 Worker 之前执行，所以哪怕 www 也挂在这个 Worker 上，请求会被规则先拦下。

#### 3. 搬完之后的收尾

- **证书**：同 zone 内 Universal SSL 已覆盖，Worker 自定义域会自动配上，不用手动上传证书。
- **回滚**：Worker 侧删除自定义域 → Pages 加回同一个域名，几十秒恢复；或者 Rollback Worker 版本（域名不用动）。
- **Pages 项目先别删**，留一周。`*.pages.dev` 地址是最快的兜底。
- **`*.pages.dev` 别被搜索引擎收录**：`_headers` 里已经加了 `X-Robots-Tag: noindex`（Header 规则支持按主机名匹配）。
- **别动其他记录**：MX、TXT 完全不受本次迁移影响。`card.ningyun.sd.cn` 原本是独立仓库，现已并入本仓库的 `/card/`，
  旧子域用 Zone 级 Redirect Rule 301 过去（见下节）。

#### 4. 旧的 `card.ningyun.sd.cn` 怎么收尾

名片站已并入 `/card/`，子域不再单独托管。保留旧地址访问能力的做法：

1. Workers → 该 Worker → Domains & Routes → 移除 `card.ningyun.sd.cn`（如果之前挂过）。
2. 在 `ningyun.sd.cn` 的 DNS 里补一条**代理状态**的占位记录（例如 AAAA 指向 `100::`），
   否则那个主机名不会被解析到 Cloudflare，规则也就没机会执行。
3. Zone → **Rules → Redirect Rules → Create rule**：
   - 匹配：`http.host eq "card.ningyun.sd.cn"`
   - 类型：Dynamic redirect
   - 目标表达式：`concat("https://www.ningyun.sd.cn/card", http.request.uri.path)`
   - 状态码：**301**，勾选保留查询字符串

这样 `card.ningyun.sd.cn/ny/` 会自动跳到 `/card/ny/`，已经印在名片或二维码上的旧链接继续可用。

> 不用 `_redirects` 做这件事——官方明确不支持域名级跳转（[文档](https://developers.cloudflare.com/workers/static-assets/redirects/)）。

### 其他静态托管

GitHub Pages、Vercel、Netlify、对象存储 + CDN 都可以，纯静态无后端要求。

---

## 从 Pages 迁移到 Workers

### 为什么要迁

- Cloudflare 官方口径：**Pages 继续可用、没有下线计划，但所有新功能只做在 Workers 上**，新项目建议直接用 Workers。
- 对本站这种纯静态站，两者**费用一致**：静态资源请求在 Workers 上同样免费，不消耗 Worker 调用额度。
- 迁移后能用到 Pages 没有的东西：渐进式部署（Gradual Deployments）、更完整的日志与可观测性、版本回滚、预览环境。

### 本站对应的改动

| Pages 里的概念 | Workers 里怎么写 |
|---------------|-----------------|
| Build output directory = `/` | `"assets": { "directory": "." }` |
| 自动识别 `404.html` | `"not_found_handling": "404-page"`（显式声明） |
| `_headers` / `_redirects` | 原样支持，放在静态资源目录里即可 |
| Pages 的 Preview Deployments | `"preview_urls": true` + `"previews": {}` |
| `wrangler pages deploy` | `wrangler deploy` |
| `*.pages.dev` | `*.workers.dev` |

纯静态站点**不要**写 `main` 和 `assets.binding`——`binding` 只在存在 Worker 脚本时才合法，加了会直接报错。

### 迁移后会失去的

- `*.pages.dev` 域名（换成 `*.workers.dev`，可在 dashboard 自定义子域）。
- Early Hints 需要手动配置（Workers 侧要靠 zone 设置 + Worker 返回 `Link` 头，Pages 是开箱即用）。
- 分支预览的域名控制不如 Pages 灵活（Workers 用 `<分支名>.<你的域名>`，需要开 wildcard）。
- **站外 NS 的域名无法使用**：Workers 自定义域只认本账号托管的 zone，Pages 当年允许在别家 DNS 上挂个 CNAME 接进来。

对本站来说前几项都不影响实际使用，最后一项要看你的域名 NS 在哪——迁移前务必先自查（见上文「0. 先确认前提」）。

### 参考

- [从 Pages 迁移到 Workers（官方指南）](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/)
- [Workers 静态资源配置](https://developers.cloudflare.com/workers/static-assets/binding/)
- [自定义响应头 `_headers`](https://developers.cloudflare.com/workers/static-assets/headers/)
- [跳转 `_redirects`（注意不支持域名级跳转）](https://developers.cloudflare.com/workers/static-assets/redirects/)
- [Workers 对比 Pages 功能矩阵](https://developers.cloudflare.com/workers/static-assets/compatibility-matrix/)

---

## 浏览器支持

| 浏览器 | 版本 |
|--------|------|
| Chrome / Edge | 90+（推荐最新版） |
| Firefox | 89+ |
| Safari（含 iOS） | 16+ |

用到的现代特性：CSS 变量、Grid、`aspect-ratio`、`overflow: clip`、`clamp()`、`prefers-color-scheme`、
`prefers-reduced-motion`；原生 JavaScript，无框架无依赖。更老的浏览器会降级为可用但朴素的样式。

---

## 优化记录

### 2026-11 · 全站重构

**修复的问题**

- 移动端横向溢出：原英雄区用 `flex: 1 1 400px` 的固定基准宽度，窄屏下把标题、正文、按钮推出屏幕外；
  改为 Grid + `minmax(0, …)` 约束，实测 320–1920px 全程无横向溢出。
- 移动端菜单收起时仍有一截露在导航栏下（`translateY(-110%)` 只能移出自身高度的 110%，面板比视口矮时就会残留），
  且收起后链接依然可被 `Tab` 聚焦；改为 `visibility: hidden` + 固定定位在导航栏下方。
- 深色模式下卡片仍是白底黑字：补齐全部颜色变量，深色模式现在完整生效。
- 英雄区背景的 `onerror` 是一段永远不触发的死代码（CSS 背景图不会触发 `onerror`）。
- 幻灯片用绝对定位切换，切换瞬间容器高度跳变；改为 `aspect-ratio` 固定画幅，同时消除布局抖动。
- `<a href="javascript:void(0)">` 触发弹窗、`<div>` 当箭头/圆点/汉堡按钮：全部换成语义化 `<button>`。

**新增的能力**

- 浅色 / 深色双主题（跟随系统）。
- 键盘可达：跳转链接、焦点环、弹窗焦点陷阱、`Esc` 关闭、方向键翻页、`aria-expanded` 等状态属性。
- `prefers-reduced-motion` 降级；粒子动画在后台标签页暂停、按 DPR 渲染。
- 图片懒加载 + 首屏 `fetchpriority` + 轮播画幅占位，消除 CLS。
- 结构化数据、Open Graph、Twitter Card、`canonical`。
- 「远程协助与排障」服务卡片（原页面文案已提到远程协助，但服务区没有对应条目）。

**移除的东西**

- `placehold.co` 占位图回退：多一个外部依赖、离线时反而拖慢首屏，现在图片缺失时显示 `alt` 文本。
- 内联 `onerror` 与 `javascript:` 伪链接。

### 2026-11 · 为迁移 Workers 补的文件

- `wrangler.jsonc`：纯静态 Workers 配置（`assets.directory` + `not_found_handling`，不含 `main` / `binding`）。
- `404.html`：品牌风格的 404 页，`not_found_handling: "404-page"` 需要它。
- `_headers`：`nosniff`、`Referrer-Policy`、`X-Frame-Options`、`Permissions-Policy` 四项安全头。
  默认缓存策略（`max-age=0, must-revalidate` + ETag）保持不变——9 个文件的站点靠 304 校验足够快，
  而且能保证「换同名图片立刻生效」这个现有工作流不被打断。
- `.assetsignore`：把 `README.md`、`wrangler.jsonc` 等非站点文件排除在发布内容之外。

---

## 许可证

本项目仅供寧雲技术支持中心及其成员使用，保留所有权利。
第三方可参考借鉴，但请勿直接商业使用。

---

## 联系我们

- 📧 邮箱：`nypub1916@ningyun.top`
- 🐧 QQ：`3665881428`
- 🌐 官网：`https://ningyun.icu`
- 📇 名片页：`https://www.ningyun.sd.cn/card/ny/`
- 📁 GitHub：[NingyunTechSupport](https://github.com/NingyunTechSupport)

---

© 2026 寧雲技术支持中心. All rights reserved.
