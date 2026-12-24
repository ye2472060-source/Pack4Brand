# Pack4Brand — AI 上下文（先读这一份）

更新：2026-12-25。进度细节见 [STATUS.md](STATUS.md)，执行规则见 [AGENTS.md](AGENTS.md)。

## 这是什么

Pack4Brand 是 Avery 的定制印刷包装副业：按客户需求整合中国供应链、逐单匹配供应商报价的服务商，**不是固定目录/固定 MOQ 的工厂**。目标客户是 DTC 品牌、电商经营者、独立零售商与小型商家。网站和社媒的任务是吸引合格询盘，不是展示产品大全。

## 定位口径（唯一权威版，其他文件只链接不复述）

- 主卖点：**Flexible Order Quantities / Custom Packaging Sourcing / Made Around Your Brand**
- 无统一 MOQ；「From a few hundred to 50,000+ pieces」只是宽泛参考区间，不是承诺的起订量或上限。更小/更大的单也可先收需求再核实。
- Low MOQ 可以出现，但不当主标题/主卖点（2026-12-15 Avery 拍板）。
- 品类不预设固定目录，按需求匹配；常规体积优先。气泡袋/气柱袋默认降优先级（运费），逐单评估，不永久禁做；protective packaging 不是主线，不要写进定位。
- 服务线含 **Custom Labels & Stickers**，包括「通货包装 + 定制标签」的轻量品牌化路径。
- 中国发货如实说（Ships from China 透明披露、不占主视觉）；不暗示海外生产/海外仓。
- Free basic design assistance 仅指基础设计协助，不承诺完整品牌设计。
- 认证：只能说可协助寻找符合要求的供应商；未核验证书主体/范围/有效期前，不得宣称已具备。食品级、环保、可回收同理。
- AI 图只作概念/灵感展示，不得冒充真实样品、生产现场或客户案例。
- 公开联系方式：hello@pack4brand.com、WhatsApp +86 19527788947、pack4brand.com。

## 分工

- **Avery**：供应链整合、询价报价成交、LinkedIn 个人主页、全渠道监督、设计审美拍板。
- **Aster**：整体战略、营销方向、跨 AI 协调、知识库治理。
- **Milo**：IG/FB 内容、视觉、发布、基础互动、第一轮询盘接待（只收集需求，报价转 Avery）。
- **网站**：方法未定（见下）。报价承诺、花钱投流必须先经 Avery。

## 当前状态（一句话版）

品牌、定位、设计规范、社媒打法、研究数据已定版；社媒冷启动运营中；**正式网站未上线**，pack4brand.com 现在是占位页。建站试过多种方法都不理想：2026-12-25 用 Jetpack 连 AI 做的 Hostinger 草稿页 Avery 已判定为废稿、不能用、不要在其基础上继续；建站路线重新待定，不要默认任何一种方法（WordPress/Elementor/静态站等）为既定方案。

## 仓库结构

| 路径 | 内容 |
|---|---|
| [STATUS.md](STATUS.md) | 进度总表：已完成（带日期+链接）/ 进行中 / 待办 / 待 Avery |
| [design/design-system.md](design/design-system.md) | 配色、字体、间距、图形、图片规范、Logo |
| [design/page-specifications.md](design/page-specifications.md) | 各页面结构与模块 |
| [design/approved-prototype/](design/approved-prototype/README.md) | 定版原型截图（待 Avery 上传，留空） |
| [website/implementation.md](website/implementation.md) | 建站现状、各版本状态、未定事项 |
| [website/reusable-patterns.md](website/reusable-patterns.md) | 可复用区块规范 |
| [website/change-log.md](website/change-log.md) | 网站修改记录（只记重要变更） |
| [content/seo-and-pages.md](content/seo-and-pages.md) | SEO 决策、页面规划、验证门 |
| [content/supply-facts.md](content/supply-facts.md) | 供应事实与文案红线（待 Avery 填真实数据） |
| [content/inquiry.md](content/inquiry.md) | 询盘表单字段与接待流程 |
| [social/playbook.md](social/playbook.md) | IG/FB/LinkedIn 打法与生图规则 |
| [research/](research/README.md) | 市场/客户/竞品/关键词研究结论与原始数据 |
| [assets/asset-library.md](assets/asset-library.md) | Logo、图片清单及用途（图片文件待 Avery 上传） |
| `index.html` + `CNAME` | pack4brand.com 当前占位页（GitHub Pages），勿删 CNAME |

通用知识（建站技术、Agent 组装、SEO 方法论等）不在本仓，在知识库仓库 `personal-project-ai`。Notion 只做轻量看板（状态/下一步/链接），不存正文副本。

## 给接手 AI 的规则

1. 先读本文件 + STATUS，再读与任务相关的那一份，不要全仓通读。
2. 不编造供应事实：MOQ、价格、交期、认证、产能、客户案例一律以 [content/supply-facts.md](content/supply-facts.md) 和 Avery 确认为准。
3. 区分已确认事实 / 研究假设 / 待核实，写文件时标注。
4. 改动先本地做完验证，再统一提交；不要把实验直接推到线上分支。
5. 进度变化只更新 STATUS.md 和 change-log.md，不要新建状态文件。
