<div align="center">
  <h1>寧雲技术支持中心 · 技术支持名片</h1>
  <p><strong>红蓝白配色 · 纯静态 · 响应式设计</strong></p>
</div>

---

## 说明

名片页已并入官网仓库，随官网一起部署到 Cloudflare Workers。

| 页面 | 地址 |
|------|------|
| 技术支持名片（寧雲） | https://www.ningyun.sd.cn/card/ny/ |
| 旧入口 | `/card/` → 自动跳转到 `/card/ny/` |

## 目录结构

```
card/
├── index.html     # 旧入口，自动跳转到 ./ny/
├── ny/
│   ├── index.html     # 寧雲技术支持名片
│   ├── avatar.jpg     # 头像
│   └── wechat-qr.jpg  # 微信二维码
├── me/            # 个人名片（不在官网发布清单内）
└── zhh/           # 之槐旧名片（已下线，不在官网发布清单内）
```

## 修改内容

- **姓名 / 职务 / 单位**：搜索 `card/ny/index.html` 里的 `class="name"`、`class="role"`、`class="org"`
- **服务项目**：搜索 `class="services"`，增删 `.service` 块
- **联系方式**：搜索 `class="contact-grid"`；邮箱在 `mailto:`、`contact-value` 和 JSON-LD 各出现一次
- **社交链接**：搜索 `class="social"`，微信按钮打开二维码弹窗，外链会弹二次确认

## 图片

| 文件 | 用途 | 建议尺寸 |
|------|------|----------|
| `ny/avatar.jpg` | 头像 | 800×800 以内，1:1 |
| `ny/wechat-qr.jpg` | 微信二维码 | 600×600，正方形 |

## 隐私与发布

- `me/`（个人名片）和 `zhh/`（旧成员名片）已写入仓库根 `.assetsignore`，不会随官网 Worker 发布
- `README.md`、`.keep` 同样不会发布

## 许可证

本项目仅供寧雲技术支持中心使用，保留所有权利。

---

© 2026 寧雲技术支持中心
