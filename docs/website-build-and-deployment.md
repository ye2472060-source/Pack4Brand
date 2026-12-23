<!-- Source: Pack4Brand｜网站设计与 WordPress 实施 | Notion: https://www.notion.so/430fe7f9df2481758a60dac4c3d6ee37 | Exported: 2026-12-21T10:49:03.611Z -->

# Pack4Brand｜网站设计与 WordPress 实施

> **历史重复文件。** 本文件与 `docs/operations/website-design-and-wordpress.md` 来源相同。保留用于追溯，不作为当前运行手册。当前事实以 [PROJECT_STATUS.md](PROJECT_STATUS.md) 为准。

> **Historical duplicate notice (2026-12-23):** This file duplicates the Notion export in `docs/operations/website-design-and-wordpress.md`. Its 2026-12-14 WordPress.com staging and VPS/LEMP details are stale. Current confirmed implementation: HTML pages are prototypes; Grok Bot recreated the site with WordPress + Elementor + Astra; a Local WP package was uploaded to the server by FTP; server setup is not fully working and pages are incomplete. Long-term platform/build route remains undecided. Keep this duplicate for source traceability; do not use it as the current deployment runbook.

> Imported from Notion. This snapshot preserves Notion-flavored Markdown and embedded media references. For media, open the source Notion page if a notion-file-block reference cannot be rendered in GitHub.

<callout icon="🛠️" color="purple_bg">
<b>模块用途：</b> 网站信息架构、视觉设计、HTML 原型、WordPress 导入与页面验收。当前实际执行状态以本页最新进展为准。
</callout>

## 01｜当前实施状态

<callout icon="g" color="green_bg">
<b>已完成：</b> 首页扩展版原型已导入 WordPress 私有预览站；现有页面可在 WordPress 中继续调整。

<b>当前阶段（2026-12-14 更新）：</b> [pack4brand.com](http://pack4brand.com) 已上线占位站（GitHub Pages + Cloudflare [DNS），hello@pack4brand.com](mailto:DNS%EF%BC%89%EF%BC%8Chello@pack4brand.com) 邮件转发已通。正式 WordPress 站未建：顺序为先关键词调研（待 Avery 提供共享 Semrush 账号与三份关键词表），再建站；主机方案（VPS/托管）待 Avery 选。以下部署流程为后续实施参考。

<b>尚未完成：</b> 关键词调研、WordPress 正式站、产品等内页、真实询盘处理流程。（域名绑定与占位站发布已完成。）
</callout>

## 02｜已梳理的建站工作流

将网站制作拆成两条可切换的生产线：

- <b>效率优先线</b>：适用于 SEO 内容站、普通 B2B 信任与询盘站。重点是信息架构、页面覆盖、内容组织、可维护性和尽早上线。
- <b>品牌视觉优先线</b>：适用于更重视品牌辨识度与视觉体验的网站。先探索视觉方向和图片原型，再进行视觉逆向工程、设计规范提取和代码实现。

品牌视觉线建议步骤：

参考网站与视觉探索 → 图片原型 → 视觉逆向工程 → [DESIGN.md](http://DESIGN.md) → HTML/CSS → 浏览器截图验收与定点修复 → WordPress 转换。

## 03｜关键方法

- 图片原型用于确定整体视觉、比例、空间关系、留白和视觉重心；它不是可直接运行的网页，也不能保证代码自动还原。
- 视觉逆向工程需要拆解容器宽度、区块高度、列比例、间距、字体层级、图片裁切、组件状态和响应式规则，再沉淀为设计规范。
- HTML 实现后必须用浏览器截图与原型逐区块对照；修复时只处理明确偏差，避免无关重构。
- WordPress 导入后仍需检查编辑器兼容性、移动端布局、表单处理和实际可维护性。

## 04｜工具方案（候选，不等于全部已定）

- <b>ChatGPT</b>：设计方向讨论、图片原型、视觉逆向工程、设计规范与截图验收。
- <b>Gemini</b>：研究、方案讨论和备选页面生成。
- <b>Google Antigravity</b>：本地代码 Agent 候选，适合读取项目文件、编写 HTML/CSS、本地预览和定点修复；是否作为正式主工具仍需实测。
- <b>Google AI Studio</b>：浏览器内快速生成与预览备选方案；是否适合当前轻量工作流仍需实测。
- <b>VS Code + GitHub Copilot Free</b>：辅助阅读和小范围代码修改，不作为当前首选 Agent 工作流。

不为使用某个工具而增加复杂度；先用真实页面验证，再决定固定工具组合。

## 05｜视觉参考与原型图

以下是项目早期保留的视觉参考和原型截图，作为设计过程资料；当前已确认的设计基线以《Pack4Brand｜设计上下文规范》为准。

图片原型1

<image source="notion-file-block://430fe7f9-df24-811a-b808-d7756a2bc48a/eb4838e8-f278-467f-ab71-40e85be509b1?space_id=e75fe7f9-df24-8121-905e-000385e45685&name=1.png" />

图片原型2

<image source="notion-file-block://430fe7f9-df24-8187-95f0-fb08d5503332/00fac9ab-9a15-49b5-bd0e-4703f583f8ff?space_id=e75fe7f9-df24-8121-905e-000385e45685&name=2.png" />

<embed source="notion-file-block://434fe7f9-df24-8041-af78-efd195957eee/6b9c5b4e-843c-49fd-b57e-cfba57a8583f?space_id=e75fe7f9-df24-8121-905e-000385e45685&name=index.html" />

## 06｜WordPress 预览与验收

<b>预览站：</b> [打开 Pack4Brand 首页预览](https://insightful-fan-post.wpcomstaging.com/?share=036d7c6331400ddd37084e97c013a9a2962a892f7140da5182a2dc2239dc67a5)

<b>管理入口：</b> [WordPress 管理后台](https://my.wordpress.com/sites/insightful-fan-post.wpcomstaging.com)

已知情况：

- 已导入 1 个首页、268 个区块；导入报告显示 0 内容丢失、0 缺失图片源、0 未解析站内链接。
- 质量检查仍有 HTML fallback / core HTML block 警告，需要在 WordPress 编辑器中检查。
- 首页比例、字体、不规则色块等细节留待 WordPress 内微调。
- 当前预览站尚未发布，也未绑定正式域名。
- 询盘与订阅表单尚未接入后台。
- 当前部分图片是占位素材，不能作为真实客户案例证明。

## 07｜下一步

1. 确认域名、VPS 服务商/地区/预算，以及当前 [WordPress.com](http://WordPress.com) staging 站的完整迁移权限。
2. 按本页「云服务器部署与快速上线」流程初始化 VPS，部署 LEMP 与 WordPress。
3. 迁移或重建首页，完成桌面/移动端校准，再补齐首期核心内页。
4. 接入可用询盘表单和邮件接收，替换占位素材并核实供应链文案。
5. 完成 HTTPS、备份、安全与 SEO 基础检查后，再切换正式域名。

## 08｜流程手册

Miro 画布已整理「阶段 × 工具 × 提示词」操作手册，覆盖项目立项、关键词与结构、视觉探索、视觉逆向工程、HTML/CSS 实现、截图验收、WordPress 转换等阶段。

[Miro：Pack4Brand AI 辅助建站流程与操作手册](https://miro.com/app/board/uXjVEGe371g=/)

## 09｜资料边界

- 跨页面复用的品牌视觉标准见《Pack4Brand｜设计上下文规范》。
- 本页只记录建站流程与实施进度，不重复收录设计规范全文。
- 供应商能力、MOQ、工艺、交期等必须以核实后的资料为准。

<callout icon="📁" color="gray_bg">
<b>本地工作区历史参考文件（路径需在本地确认）</b>

位置：<code>goals/customized-packaging-b2b-independent-site/files/</code>

- <code>B2B站-周五开工一页纸-定制印刷包装版-12-04.md</code>
- <code>B2B站-周六上午开工单-pack4brand-12-05.md</code>

这些文件是原项目主页中记录的本地工作区材料，不是 Notion 附件；如本地文件已迁移，以实际目录为准。
</callout>

## 10｜云服务器部署与快速上线（本轮新增）

<callout icon="🎯" color="blue_bg">
<b>本阶段目标：</b> 将 Pack4Brand 从 [WordPress.com](http://WordPress.com) 私有预览环境迁移/重建到自主管理的云服务器，完成正式域名访问、HTTPS、基础备份与可用询盘。部署过程同时作为 Linux、SSH、Web 服务、数据库、DNS 和网站运维的实操训练。

<b>推荐路线：</b> Ubuntu Server LTS + Nginx + PHP-FPM + MariaDB + WordPress（LEMP）。第一轮采用原生安装，不先引入 Docker、面板或复杂自动化，便于理解每个服务的作用和排错路径。后续熟悉后再考虑 Docker 化。
</callout>

### A. 上线策略与范围控制

- 先上线可用的 MVP，不等待所有产品资料和全部页面完美。首期至少包含：首页、产品/定制能力概览、定制流程、About、FAQ、Contact。
- 当前 [WordPress.com](http://WordPress.com) staging 站作为设计参考和迁移来源，先保留，不要提前删除或取消。
- 新 VPS 上建议先建立全新的 WordPress 环境，再迁移内容/页面；如果当前 [WordPress.com](http://WordPress.com) 计划不支持完整站点导出或迁移插件，则先评估页面导出能力，必要时在 VPS 上按现有设计重新搭建。标准 WordPress 内容导出不等于完整迁移主题、插件和布局，必须先验证迁移方式。
- 正式切换域名前，使用临时域名/服务器 IP 或本地 hosts 做验收；DNS 最后切换，避免影响当前预览站。
- 未核实的 MOQ、材料、工艺、交期、供应商能力和客户案例不写成确定承诺。图片占位素材不能伪装成真实案例。

### B. 阶段流程与操作清单

#### 阶段 0｜确认资源与备份（开始前）

1. 确认正式域名是否已购买、DNS 管理商和账号可用性；域名方向暂定 [pack4brand.com](http://pack4brand.com)，购买状态待确认。
2. 确认 VPS 服务商、机房区域、预算、付款方式及服务器是否允许部署 WordPress。机房位置根据目标客户主要地区决定；若选择中国大陆机房，需先核实域名备案等合规要求。
3. 在 [WordPress.com](http://WordPress.com) 后台确认站点套餐、是否允许安装迁移/备份插件、是否可导出完整站点。
4. 导出当前站点内容；如具备完整备份能力，额外备份主题、插件、媒体和数据库。下载到本地并确认文件可打开。
5. 保存当前首页截图、页面 URL、菜单结构、字体/颜色/布局规范和表单状态。
6. 不要在新站验收完成前修改或删除旧站。

<b>验收点：</b> 有可回退的旧站；域名、VPS 和迁移路径明确；至少有一份本地备份。

#### 阶段 1｜购买并初始化 VPS

建议起步配置：2 vCPU、2–4 GB RAM、40 GB 以上 SSD；优先选 Ubuntu Server 24.04 LTS（或服务商当前提供的受支持 Ubuntu LTS 镜像）。单站 MVP 不需要一开始购买高配机器。

1. 创建 VPS，记录公网 IPv4、机房区域、系统版本、续费价格和服务商控制台入口。
2. 首次登录后创建普通 sudo 用户；配置 SSH 公钥登录。
3. 测试新用户可登录后，再考虑关闭 root 远程登录和密码登录；修改 SSH 配置前保持当前会话，避免把自己锁在服务器外。
4. 配置云厂商安全组/防火墙：只开放 SSH（最好限制为自己的管理 IP）、HTTP 80、HTTPS 443；数据库端口 3306 不对公网开放。
5. 更新系统软件包，设置时区，确认系统时间同步。

常用检查命令（在本地终端执行 SSH 登录后，命令在服务器中运行）：

```bash
ssh 用户名@服务器公网IP
sudo apt update && sudo apt upgrade -y
whoami
lsb_release -a
free -h
df -h
```

<b>验收点：</b> 可通过 SSH 稳定登录；sudo 正常；系统更新完成；公网只开放必要端口。

#### 阶段 2｜安装 Web 运行环境（LEMP）

组件关系：

- Linux/Ubuntu：服务器操作系统。
- Nginx：接收访客 HTTP/HTTPS 请求并提供静态文件。
- PHP-FPM：执行 WordPress 的 PHP 程序。
- MariaDB：保存 WordPress 页面、文章、用户、设置等结构化数据。
- WordPress：网站内容管理和页面后台。

建议按顺序安装 Nginx、MariaDB、PHP-FPM 及 WordPress 所需 PHP 扩展。具体 PHP 版本和包名以 VPS 实际 Ubuntu 镜像仓库为准，不要照抄其他系统版本的 socket 路径。

1. 安装 Nginx，检查服务状态和默认欢迎页。
2. 安装 MariaDB，运行安全初始化；创建独立数据库和专用数据库用户，使用强密码，不使用数据库 root 账号连接 WordPress。
3. 安装 PHP-FPM 及常见扩展：mysql、curl、gd、mbstring、xml、zip、intl、imagick（按主题/插件实际需求取舍）。
4. 配置 Nginx server block，网站根目录建议使用独立路径，例如 /var/www/pack4brand。
5. 配置 PHP-FPM 与 Nginx 通信；按最小权限原则设置文件/目录属主和权限。
6. 配置完成后先执行 nginx -t，再 reload；查看 Nginx、PHP-FPM、MariaDB 服务状态和日志。

<b>验收点：</b> Nginx 欢迎页可访问；PHP 测试文件能正常执行（确认后立即删除 phpinfo 测试文件）；数据库可本机连接；3306 未对公网开放。

#### 阶段 3｜安装 WordPress

1. 从 WordPress 官方渠道下载稳定版程序，解压到网站根目录。
2. 创建并配置 wp-config.php，写入数据库名、数据库用户、密码和安全密钥；不要把密码发到聊天或提交到公开 Git 仓库。
3. 配置 Nginx 的 WordPress permalink 重写规则，保证固定链接可用。
4. 浏览器访问临时地址，完成 WordPress 初始化，创建独立管理员账号。
5. 设置站点语言、时区、固定链接；关闭不必要的默认主题/插件。
6. 检查 WordPress 后台的站点健康状态、PHP 内存限制、上传限制和文件权限。

<b>验收点：</b> 后台可登录；首页可访问；固定链接刷新不出现 404；媒体上传成功。

#### 阶段 4｜迁移或重建现有页面

先做一次小规模试迁移，再决定全量迁移方式。

1. 盘点当前 staging 站页面、菜单、媒体、主题、插件和 HTML 区块。
2. 如果可执行完整迁移：在新站安装兼容的迁移工具，迁移文件与数据库；迁移前再次备份目标站。
3. 如果只能导出内容：导入页面/文章/媒体后，重新配置主题、菜单、全局样式和必要插件；首页的自定义 HTML/CSS 区块需逐项检查。
4. 处理旧域名与新域名 URL：使用可靠的 WordPress 搜索替换方式处理数据库中的旧 URL，避免直接对序列化数据做普通文本替换。
5. 重新设置菜单、Logo、站点图标、字体、全局颜色、页面模板和固定链接。
6. 对首页桌面端、平板和手机端逐屏验收；重点检查不规则色块、字体比例、间距、图片裁切和导航。
7. 检查 HTML fallback/core HTML block 的编辑兼容性；关键模块尽量保留可维护的区块或模板，不要把整个站变成无法编辑的一大段代码。

<b>验收点：</b> 页面、图片、菜单、样式基本完整；无明显旧域名残留；移动端可用；后台能继续编辑。

#### 阶段 5｜域名解析与 HTTPS

1. 在 DNS 服务商添加根域名 A 记录指向 VPS 公网 IP；www 子域名按需要设置 A 或 CNAME。
2. 如果服务器没有配置 IPv6，不要保留指向错误地址的 AAAA 记录。
3. 等待 DNS 生效，用 dig 或在线 DNS 检查工具核对解析结果。
4. 确认云安全组和服务器防火墙允许 80/443。
5. 使用 Certbot + Let's Encrypt 为根域名和 www 域名申请证书，并配置 Nginx 自动跳转 HTTPS。
6. 检查证书有效期、自动续期任务和 HTTP 到 HTTPS 跳转。
7. 在 WordPress「设置 → 常规」确认 WordPress 地址和站点地址均为最终 HTTPS 域名。

<b>验收点：</b> 根域名和 www 按预期访问；浏览器无证书警告；HTTP 自动跳转 HTTPS；续期测试通过。

#### 阶段 6｜上线前功能与内容验收

- [ ] 首页桌面端、移动端布局检查。
- [ ] 产品/服务页面内容准确，不夸大供应链能力。
- [ ] Contact 表单实际提交成功，邮件能收到；同时测试垃圾邮件和失败提示。
- [ ] 邮件发送配置可靠（必要时使用 SMTP 服务，不依赖服务器默认 PHP mail）。
- [ ] 所有菜单、按钮、内链、外链和图片正常。
- [ ] 404 页面、固定链接、搜索、隐私政策等基础页面可用。
- [ ] WordPress、主题、插件均更新到兼容稳定版本，删除未使用插件和主题。
- [ ] 管理员账号启用强密码与双重验证（如可用）；限制登录尝试。
- [ ] 备份文件不放在公开网站目录中。
- [ ] 搜索引擎可见性开启；robots.txt、Sitemap、canonical、页面标题和描述检查。
- [ ] 接入 GA4 / GSC（如已准备好验证权限），记录上线日期作为数据基线。

<b>验收点：</b> 用访客身份完成一次完整浏览和询盘提交；从手机网络访问也正常。

#### 阶段 7｜正式切换与回滚准备

1. 选择低访问时段切换 DNS。
2. 切换前再做一次旧站和新站备份。
3. 切换后检查 DNS、HTTPS、首页、内页、表单和后台登录。
4. 观察 Nginx 错误日志、PHP-FPM 日志、数据库状态和服务器资源。
5. 旧 [WordPress.com](http://WordPress.com) staging 站至少保留一段时间，确认新站稳定后再决定是否停用。
6. 如果出现严重故障，优先将 DNS 回切旧站；不要在故障状态下同时大范围改动数据库和文件。

<b>正式上线定义：</b> 域名稳定访问、HTTPS 正常、核心页面可用、询盘可接收、备份可恢复、搜索引擎可抓取。

#### 阶段 8｜上线后的最低维护 SOP

- 每周：检查表单、网站可访问性、磁盘空间、异常登录和错误日志。
- 每次更新前：先备份；优先在测试环境更新主题/插件，再更新正式站。
- 每月：执行一次备份恢复演练，检查证书自动续期、系统更新和账号权限。
- 备份至少保留服务器之外的一份副本；数据库与网站文件都要备份。
- 记录每次变更：日期、修改内容、原因、结果和回滚方式。

### C. 推荐学习顺序与排错方法

不要一次性复制一大段部署脚本。每个阶段按「理解目的 → 执行一组命令 → 检查结果 → 记录问题 → 再进入下一阶段」推进。遇到错误先看服务状态和日志，不要连续盲目重装。

常用排错命令：

```bash
sudo systemctl status nginx
sudo systemctl status mariadb
sudo systemctl status php*-fpm
sudo nginx -t
sudo journalctl -u nginx -n 100 --no-pager
sudo tail -n 100 /var/log/nginx/error.log
sudo ss -tulpn
```

常见问题定位：

- 连接超时：先查云安全组、UFW、DNS 和服务监听端口。
- 502 Bad Gateway：检查 PHP-FPM 是否运行、Nginx socket 路径是否匹配。
- 403：检查网站目录权限和 Nginx 配置。
- 404：检查 WordPress permalink 重写规则及 Nginx 配置。
- 数据库连接失败：检查数据库服务、库名、用户名、密码和 wp-config.php。
- HTTPS 申请失败：检查 DNS 是否已指向本机、80 端口是否可从公网访问。

### D. 当前待确认事项

- [ ] 正式域名是否已经购买，以及 DNS 管理平台。
- [ ] 云服务器服务商、预算和部署地区。
- [ ] 服务器操作系统是否选择 Ubuntu 24.04 LTS。
- [ ] 当前 [WordPress.com](http://WordPress.com) staging 站的套餐与完整迁移权限。
- [ ] 首期上线页面清单与询盘接收邮箱。
- [ ] 是否已有可用的 SMTP 邮件服务。

### E. 参考资料

- [WordPress 官方：迁移 WordPress](https://developer.wordpress.org/advanced-administration/upgrade/migrating/)
- [WordPress.com：导出完整网站的条件与方法](https://wordpress.com/support/export-an-entire-website-with-a-plugin/)
- [Ubuntu 官方：申请 TLS/Let's Encrypt 证书](https://ubuntu.com/server/docs/how-to/security/obtain-tls-certificates/)
- [Ubuntu VPS 上部署 WordPress 的 LEMP 参考步骤](https://docs.ariaservice.net/en/tutorials/wordpress-lemp-ubuntu)

> 说明：本流程是本项目的建议实施方案，不代表服务器、域名或迁移权限已经购买/确认。具体命令会根据最终 VPS 系统版本、PHP 版本、域名和服务商环境逐步校准。

<page url="https://app.notion.com/p/431fe7f9df24811ba7f3f1c6bc5e279a">
Pack4Brand｜建站技术基础与部署架构理解
</page>

## 本轮进度更新｜域名与技术学习路线

- [x] 已购买正式域名 [pack4brand.com](http://pack4brand.com)，注册商/DNS 管理平台为 Cloudflare。
- [ ] 暂不购买 VPS；先完成 HTML 原型到 LocalWP WordPress 的转化。
- [ ] 本地 WordPress 页面与功能验收通过后，再购买 VPS 并亲自部署 LEMP。
- [ ] 将本地 WordPress 文件与数据库迁移到 VPS，配置 Cloudflare DNS 和 HTTPS。
- [ ] 首期可先通过访问门槛保护网站，不公开开放索引；SEO 准备完成后再开放访问和收录。
- [x] 新建技术理解文档：《Pack4Brand｜建站技术基础与部署架构理解》，用于解释 VPS、Linux、SSH、LEMP、WordPress、DNS、HTTPS、安全与迁移路线。

<b>当前下一步：</b> 回到现有 HTML 原型，确定 WordPress 的主题/编辑器实现方式，并在 LocalWP 建立正式开发站。
