<div align="center">
  <img src="./hero-image-1.jpg" alt="官网预览" width="600" style="border-radius: 16px; box-shadow: 0 8px 24px rgba(0,0,0,0.2);" />

  # 寧雲技术支持中心 · 官方网站

  **专注 Windows 系统定制、优化与软件部署**

  [![Cloudflare Pages](https://img.shields.io/badge/部署-Cloudflare%20Pages-F38020?logo=cloudflare&logoColor=white)](https://ningyun.icu)
  [![GitHub](https://img.shields.io/badge/仓库-NingyunTechSupport-24292E?logo=github)](https://github.com/NingyunTechSupport)
</div>

---

## 项目简介

这是寧雲技术支持中心的官方宣传页，展示团队的核心服务、技术栈、成员信息，并提供在线咨询入口。网站采用红蓝白科技风配色，包含粒子动画、幻灯片轮播与交互弹窗，纯静态部署于 Cloudflare Pages。

### 主要功能

- **毛玻璃英雄区** + 三图自动轮播幻灯片
- **浅藏蓝服务卡片区**，悬停带发光效果
- **红色技术栈标签区**，悬停蓝色高亮
- **藏青色关于我们**板块
- **红色 CTA 联系区**，按钮直达名片导航页
- **咨询价格弹窗**：可滑动查看企业微信二维码与服务价目表，价目表支持点击全屏查看
- 全站**轻量粒子动画**（红蓝白配色，带连线效果）
- 移动端汉堡菜单与触摸滑动支持

---

## 访问地址

- **官网主页**：`https://www.ningyun.sd.cn`
- **名片导航页**：`https://card.ningyun.sd.cn`（选择您的技术支持）

---

## 技术栈

- **纯静态** HTML / CSS / JavaScript（无框架）
- **Canvas** 粒子动画
- **原生 CSS 动画**（渐变、发光、浮动）
- **Cloudflare Pages** 一键部署，全球 CDN 加速

---

## 快速部署

1. **Fork 本仓库** 或直接克隆
   ```bash
   git clone https://github.com/NingyunTechSupport.git
   cd NingyunTechSupport
   ```
2. 修改 `index.html` 中的个人信息（邮箱、链接等），替换 `img/` 目录下的图片文件。
3. 将全部文件上传到 Cloudflare Pages：
   - 登录 Cloudflare → Workers & Pages → 创建 → Pages → 连接 Git 仓库
   - 构建命令：*留空*
   - 输出目录：`/`
4. 绑定自定义域名，等待 DNS 生效即可。

---

## 文件结构

```
.
├── index.html                # 官网主页
├── hero-image-1.jpg          # 幻灯片图1
├── hero-image-2.jpg          # 幻灯片图2
├── hero-image-3.jpg          # 幻灯片图3
├── hero-bg.jpg               # 英雄区背景（可选）
├── about-image.jpg           # 关于我们区域照片
├── enterprise-wechat-qr.jpg  # 企业微信二维码
├── price-list.jpg            # 服务价目表
└── favicon.svg               # 藏青色齿轮图标（内联于HTML头部）
```

---

## 自定义内容

您只需替换同名图片，即可快速修改网站展示：

| 文件名 | 用途 | 建议尺寸 |
|--------|------|----------|
| `hero-image-1.jpg` | 幻灯片图1 | 800x560 或更高 |
| `hero-image-2.jpg` | 幻灯片图2 | 同上 |
| `hero-image-3.jpg` | 幻灯片图3 | 同上 |
| `about-image.jpg` | 关于我们个人照 | 600x600 |
| `enterprise-wechat-qr.jpg` | 企业微信二维码 | 400x400 |
| `price-list.jpg` | 价目表大图 | 任意，建议 800x1200 |

修改文本直接在 `index.html` 中搜索替换即可（如邮箱、QQ、地址等）。

---

## 许可证

本项目仅供寧雲技术支持中心及其成员使用，保留所有权利。
第三方可参考借鉴，但请勿直接商业使用。

---

## 联系我们

- 📧 邮箱：`nypub1916@ningyun.top`
- 🐧 QQ：`3665881428`
- 🌐 官网：`https://ningyun.icu`
- 📁 GitHub：[NingyunTechSupport](https://github.com/NingyunTechSupport)

---

© 2026 寧雲技术支持中心. All rights reserved.
