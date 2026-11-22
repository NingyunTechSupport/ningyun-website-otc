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
├── index.html                # 全站（HTML + CSS + JS + 内联 SVG 图标）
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
└── price-list.jpg            # 服务价目表（价格弹窗第 2 页 + 灯箱大图）
```

> 标签页图标是内联在 `<head>` 里的 SVG 齿轮，**没有** `favicon.svg` 文件，无需额外上传。
> `_headers` 和 `.assetsignore` 不会被当作静态资源对外提供，只有 `index.html` / `404.html` / 图片会真正发布出去。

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
| 名片页 | `https://card.ningyun.sd.cn` | 联系区按钮、页脚 |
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

### 域名切换顺序（重要，只有这一步会短暂影响线上）

同一个主机名不能同时挂在 Pages 和 Worker 上，所以顺序必须是「先上后下」：

1. 先把 Worker 部署好，用 `*.workers.dev` 地址完整验一遍（首页、价目弹窗、图片、404）。
2. Pages → 你的项目 → **Custom domains** → 删除 `ningyun.icu`（以及 `www`，如果有）。
3. Workers → 你的 Worker → **Settings → Domains & Routes → Add custom domain** → 填入 `ningyun.icu`。
4. 等证书/路由生效（同 zone 内通常几十秒），打开首页逐项复查。
5. 观察几天再删 Pages 项目；期间它的 `*.pages.dev` 地址仍然可用，是最快的回滚手段。

> 想完全零切换窗口，可以先用 `wrangler deploy` 配一条 `new.ningyun.icu` 的 custom domain 做灰度，
> 验证完再按上面 2–3 步换主域名。Cloudflare 要求域名 NS 在本账号下，Worker 不支持站外 NS 的域名（Pages 支持）。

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

对本站来说这几项都不影响实际使用。

### 参考

- [从 Pages 迁移到 Workers（官方指南）](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/)
- [Workers 静态资源配置](https://developers.cloudflare.com/workers/static-assets/binding/)
- [自定义响应头 `_headers`](https://developers.cloudflare.com/workers/static-assets/headers/)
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
- 📇 名片页：`https://card.ningyun.sd.cn`
- 📁 GitHub：[NingyunTechSupport](https://github.com/NingyunTechSupport)

---

© 2026 寧雲技术支持中心. All rights reserved.
