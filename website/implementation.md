# 建站现状与实现记录

更新：2026-12-25。**正在尝试找到使用 AI 搭建 Hostinger 上 WordPress 主机的站的方法，方法待定。** 试过多种方法都不太理想，不要默认任何一种为既定路线；新尝试前先经 Avery 确认。

## 各版本状态（互不混淆）

| 版本 | 状态 | 说明 |
|---|---|---|
| pack4brand.com 占位页 | 线上 | 本仓 index.html + CNAME，GitHub Pages。只是占位+原型，不是正式站 |
| HTML 原型 | 参考 | 设计/版式参考，文案口径以 README 为准 |
| WordPress.com 预览站 | 历史参考 | 版式撑开但文案旧口径（Low MOQ 主标题、protective packaging、Trusted by、Fast Turnaround），不可照抄；表单未接通 |
| Local WP + Elementor/Astra（Grok Bot 重建） | 未跑通 | 经 FTP 上传服务器，部署未完全工作，页面不全 |
| Hostinger WP 草稿（Jetpack 连 AI，2026-12-25） | 尝试中 | AI 搭建方法探索的一部分，是否采用、如何调整等 Avery 决定。已知问题：桌面 Hero 窄栏逐词换行、表单视觉预览未接通、无邮箱/WhatsApp、缺 Labels 品类。草稿页 Home/About/Products/Flexible Packaging/Solutions/Get a Quote/Contact 均为 Draft、未设首页 |

主机：Hostinger WordPress Unlimited 12 个月（多项目共用）已购。域名在 Cloudflare。

## 不管用什么方法，上线前必须满足

1. 文案全站过 README 口径：无 Low MOQ 主标题、无未核实承诺（交期/认证/客户背书）、含 Custom Labels & Stickers、邮箱+WhatsApp 可见
2. 询盘表单真实提交+邮件通知+反垃圾，字段见 [../content/inquiry.md](../content/inquiry.md)
3. 桌面/平板/手机三视口实查（截图验证，不靠状态汇报）：Hero 不窄栏、不溢出、不裁切
4. 图片逐张确认主体与用途，AI 占位图不得冒充产品/案例；定版图由 Avery 上传
5. SEO 基础：标题/描述、内链、sitemap、GA4/Pixel 埋点位、UTM
6. 未经 Avery 明确批准不发布、不改首页指向

## 视觉冲突优先级

Avery 确认的原型/截图 > [design-system.md](../design/design-system.md) > 现有实现 > AI 自行理解。不把设计简化成通用矩形卡片。

## 待定

- 用 AI 搭建 Hostinger WordPress 站的方法与工具链（尝试中）
- Figma 设计源文件确切链接（待 Avery 确认）
- 首批页面清单（等关键词验证，见 [../content/seo-and-pages.md](../content/seo-and-pages.md)）
