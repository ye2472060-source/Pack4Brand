<!-- Source: Pack4Brand｜建站技术基础与部署架构理解 | Notion: https://www.notion.so/431fe7f9df24811ba7f3f1c6bc5e279a | Exported: 2026-12-21T10:49:06.572Z -->

# Pack4Brand｜建站技术基础与部署架构理解

> **参考资料而非当前架构说明。** 本文中的 VPS、LEMP、WordPress 迁移流程是技术学习材料，不代表 Pack4Brand 当前实际部署。当前已知状态：WordPress + Elementor + Astra 重建，Local WP 包通过 FTP 上传服务器但尚未完全跑通；未来页面构建路线未定。请以 [PROJECT_STATUS.md](PROJECT_STATUS.md) 为准。

> Imported from Notion. This snapshot preserves Notion-flavored Markdown and embedded media references. For media, open the source Notion page if a notion-file-block reference cannot be rendered in GitHub.

<callout icon="🧭" color="blue_bg">
这份文档用于建立 WordPress 网站从本地开发到云服务器部署的整体技术认知。采用空间结构、组件职责和请求流向来理解概念；不是要求一次性背诵命令。学习目标是能解释架构、亲手完成部署，并准确描述自己做过的工作。
</callout>

## 1. 一张空间架构图：网站由哪些部分组成？

把网站想成一栋对外营业的房子：

| 空间层 | 真实技术 | 职责 |
| --- | --- | --- |
| 访客入口 | 浏览器、域名、DNS | 访客输入域名，DNS 将域名解析为服务器 IP |
| 房屋地址 | 公网 IPv4 | 服务器在公网可被访问的网络地址 |
| 房屋本体 | VPS、CPU、RAM、SSD | 提供计算、内存、磁盘和网络资源 |
| 房屋操作系统 | Ubuntu Linux | 管理硬件资源、进程、文件、网络和权限 |
| 门厅/接待台 | Nginx | 接收 HTTP/HTTPS 请求，返回静态文件或转交 PHP |
| 工作人员 | PHP-FPM | 管理 PHP 工作进程，执行 WordPress 的 PHP 代码 |
| 档案室 | MariaDB | 保存页面、文章、用户、设置等结构化数据 |
| 经营管理系统 | WordPress | 内容管理系统（CMS），组织页面、主题、插件和媒体 |
| 室内装修/功能模块 | Theme、Block、Elementor、Plugins | 控制视觉呈现、页面编辑和扩展功能 |
| 加密门锁 | TLS/HTTPS | 加密浏览器与网站之间的数据传输 |
| 门禁 | Cloud Security Group、UFW | 限制哪些网络连接能够进入服务器 |

逻辑请求流：

```javascript
访客浏览器
   |
   | 输入 pack4brand.com
   v
DNS 查询 -> 公网 IP
   |
   v
云服务器网络入口（安全组 / 防火墙）
   |
   v
Nginx
   |------------------------------|
   | 静态资源请求                  | PHP 页面请求
   v                              v
直接返回图片/CSS/JS             PHP-FPM
                                  |
                                  v
                              WordPress
                                  |
                                  v
                               MariaDB
                                  |
                                  v
                         生成页面并返回浏览器
```

注意：这是逻辑关系。静态资源通常由 Nginx 直接返回；动态页面请求交给 PHP-FPM 执行，WordPress 按需要读取数据库。WordPress 文件和数据库都在服务器上，但它们是不同类型的数据。

## 2. VPS：租用的不是一个网站空间，而是一台虚拟服务器

<b>VPS = Virtual Private Server，虚拟专用服务器。</b>

云服务商在一台或一组物理服务器上，通过虚拟化技术划分出多个相对隔离的服务器实例。每个 VPS 有分配给它的 CPU 资源、RAM、磁盘和网络配置。

- vCPU：分配给虚拟机使用的计算资源，不一定等于独占一颗物理 CPU。
- RAM：运行程序时使用的内存。
- SSD：保存操作系统、网站文件、数据库和日志。
- 公网 IPv4：可从互联网访问的 IPv4 地址，类似房屋的公共门牌。它不等于域名。
- 机房区域：底层物理服务器所在的数据中心地区，会影响访问延迟、合规和网络质量。
- 操作系统镜像：创建 VPS 时安装的系统模板，例如 Ubuntu Server。

VPS 与独立物理服务器的主要区别：

- VPS：共享底层物理硬件，但通过虚拟化隔离资源，通常更便宜、易扩容。
- 独立服务器：租用整台物理机器，硬件资源控制权更高，通常成本也更高。
- 两者部署 WordPress 的基本逻辑相同：准备系统、安装运行环境、安装网站、配置网络与安全。

## 3. Ubuntu、Linux、LTS

- Linux：操作系统内核。
- Ubuntu：基于 Linux 内核的操作系统发行版，包含内核、系统工具、软件包管理和默认配置。
- Ubuntu Server：面向服务器场景的 Ubuntu 版本，通常没有桌面图形界面，主要通过命令行管理。
- LTS = Long Term Support，长期支持版本。意味着较长的维护和安全更新周期，适合服务器长期运行。
- Ubuntu 24.04 LTS 是一个版本名称；不是 VPS 类型，也不是一种部署架构。

可类比：个人电脑装 Windows，VPS 可以装 Ubuntu Server。两者都负责管理计算机资源，但服务器通常通过终端和远程连接管理。

## 4. SSH、公钥、私钥和公网 IP

<b>SSH = Secure Shell</b>，是一种加密的远程登录/管理协议。

本地电脑运行 SSH 客户端，通过服务器公网 IP 连接 VPS。这样不需要站在机房里操作服务器。

- 公网 IP：连接目标地址。
- SSH 用户名：说明以哪个系统用户身份登录。
- SSH 密钥：用于验证身份的一对密码学密钥。
- 公钥：放在服务器上，用于验证。
- 私钥：由操作者自己保管，用于证明身份。不要上传到公开仓库、不要发给他人。
- sudo：允许普通用户在授权情况下执行管理员级操作。

安全原则：

1. 使用普通用户日常登录，需要管理权限时使用 sudo。
2. 优先使用 SSH 密钥认证。
3. 私钥设置本地保护措施并妥善备份。
4. SSH 端口只对必要的管理来源开放；不要随意向全网开放。
5. 修改 SSH 配置时保留当前会话，先测试新会话可登录，再关闭旧方式，避免锁在服务器外。

## 5. LEMP：WordPress 的运行环境组合

LEMP 不是一个软件包，而是一组常见 Web 服务架构：

| 字母 | 组件 | 作用 |
| --- | --- | --- |
| L | Linux | 服务器操作系统 |
| E | Nginx（Engine-X） | Web Server，接收和分发 HTTP/HTTPS 请求 |
| M | MySQL 或 MariaDB | 关系型数据库 |
| P | PHP | WordPress 使用的主要编程语言 |

为什么还需要 PHP-FPM？

- PHP 是语言，不是一个持续运行的 Web Server。
- PHP-FPM 是 PHP FastCGI Process Manager，负责管理 PHP 工作进程。
- Nginx 收到动态页面请求时，将请求转给 PHP-FPM；PHP-FPM 执行 WordPress 的 PHP 代码。
- WordPress 需要数据时连接 MariaDB，生成页面后将结果返回给 Nginx，再发给浏览器。

为什么 WordPress 还需要数据库？

- WordPress 程序文件定义系统功能。
- 数据库保存网站内容和配置，例如页面正文、文章、用户、菜单、插件设置等。
- 图片等媒体文件通常保存在服务器文件目录，数据库保存媒体记录和引用信息。
- 备份网站时，通常必须同时备份文件和数据库。

Nginx、PHP-FPM、MariaDB、WordPress 并不是全部放进一个程序里，而是多个服务/程序协同工作。它们可以部署在同一台 VPS 上，也可以在规模变大时拆分到不同服务器。

## 6. WordPress 与 LocalWP 的关系

- WordPress：网站内容管理系统（CMS），由 PHP 编写，依赖数据库。
- LocalWP：本地 WordPress 开发环境管理工具。它帮助在个人电脑上创建和运行 WordPress 站点，并管理 PHP、数据库、Web Server 等环境。
- LocalWP 不是 WordPress 本身，也不需要搬到 VPS 上。
- VPS 上通常直接安装 Nginx、PHP-FPM、MariaDB 和 WordPress，不安装 LocalWP。

本地与服务器的关系：

| 本地开发 | 云服务器生产环境 |
| --- | --- |
| Windows 电脑 | VPS 虚拟服务器 |
| LocalWP 管理环境 | 自己安装和维护 LEMP |
| 本机访问/本地站点域名 | 公网 IP + 正式域名 |
| 本地数据库 | 服务器数据库 |
| 本地文件 | 服务器网站文件 |
| 本地调试 | 面向访客正式运行 |

WordPress 可以先在 LocalWP 建设，再通过迁移工具/备份恢复将文件和数据库迁移到 VPS。迁移后要检查域名 URL、序列化数据、固定链接、文件权限、PHP 版本、插件兼容性和邮件配置。

## 7. 静态网站与 WordPress 动态网站

<b>静态网站：</b>

- HTML、CSS、JavaScript、图片等文件提前生成。
- 服务器收到请求时，通常直接返回对应文件。
- 不一定需要 PHP 或数据库。
- 类比：已经完成的一幅画，挂在展示墙上。

<b>WordPress 动态网站：</b>

- WordPress 程序根据 URL、内容、主题和数据库数据动态生成页面。
- 页面可以在后台编辑，插件可扩展表单、搜索、会员等功能。
- 需要 PHP 和数据库等运行环境。
- 类比：不仅有展示画面，还有画布、工具、资料库和管理系统。

两者都可以部署在 VPS。静态站通常更轻量；WordPress 更适合需要内容管理和插件生态的场景。

## 8. 域名、DNS、Cloudflare、HTTPS

- 域名：人容易记忆的网站名称，例如 [pack4brand.com](http://pack4brand.com)。
- DNS：域名系统，把域名解析到 IP 或其他目标。
- A 记录：把域名指向 IPv4 地址。
- AAAA 记录：把域名指向 IPv6 地址。
- CNAME：把一个域名别名指向另一个域名。
- Cloudflare：可管理 DNS，也提供代理、缓存、安全等服务；购买域名不代表网站已经部署。
- HTTPS：HTTP 通过 TLS 加密后的安全通信方式。
- TLS 证书：证明网站域名与证书匹配，并支持建立加密连接。Let's Encrypt 可免费签发证书。
- DNS 解析只负责找到目标地址，不负责安装 WordPress 或生成网页。

Cloudflare DNS 可以只做 DNS 解析，也可以启用代理。首次部署时要清楚记录当前代理状态，按证书验证方式配置；不要把 DNS、代理和源站 HTTPS 混为一谈。

## 9. 安全组、防火墙、密码与备份

把安全组和防火墙理解成两道门禁：

- 云安全组：云服务商网络层的访问规则。
- UFW/系统防火墙：服务器操作系统内部的网络过滤规则。
- 常见开放端口：SSH（实际配置端口）、HTTP 80、HTTPS 443。
- 数据库 3306 通常只允许本机或私有网络访问，不应直接向公网开放。

密码与密钥：

- WordPress 管理员密码、数据库密码、SSH 私钥是不同凭据。
- 使用强且不同的密码；凭据存放在安全的密码管理工具中。
- 不把秘密写进公开 Git 仓库、截图或聊天记录。
- 数据库专用用户只授予该站点所需数据库的权限，不使用数据库 root 账号连接 WordPress。

备份：

- 网站文件：WordPress 程序、主题、插件、上传媒体、配置文件。
- 数据库：页面、文章、用户和设置等数据。
- 两者都要备份，并至少保留一份在 VPS 以外的位置。
- 有备份不等于能恢复；要定期进行恢复演练。

## 10. HTML 原型到正式 WordPress 网站：本项目实施路线

当前项目状态：

- 域名 [pack4brand.com](http://pack4brand.com) 已在 Cloudflare 购买。
- 首页视觉方向与 HTML 原型已基本确定。
- HTML 原型尚未完成 WordPress 转化。
- 尚未购买/确认 VPS，服务器部署环境待搭建。
- 当前不应假设网站已经可以完整迁移。

推荐路径：

1. <b>保留 HTML 原型</b>：把它当作视觉与结构基准，不直接丢弃。
2. <b>建立 LocalWP 正式开发站</b>：先确定主题、编辑器和页面模块策略。
3. <b>将 HTML 转化为 WordPress</b>：拆分 Header、Footer、Hero、内容区块、产品模块等；优先使用可维护的模板/区块，必要时用自定义 CSS/HTML。
4. <b>本地验收</b>：桌面、平板、手机端检查；检查表单、菜单、图片、字体、固定链接。
5. <b>购买 VPS 并部署 LEMP</b>：学习 SSH、Linux、Nginx、PHP-FPM、MariaDB 和 WordPress 安装。
6. <b>迁移到 VPS</b>：迁移文件与数据库，调整正式域名 URL，测试后台和前台。
7. <b>配置 Cloudflare DNS 与 HTTPS</b>：先用临时地址/受保护访问验收，再切换正式域名。
8. <b>先上线但暂不公开索引</b>：在 SEO 准备完成前，用 HTTP 身份验证或 Cloudflare Access 限制访问；WordPress 的“建议搜索引擎不索引”只是请求，不是访问控制。
9. <b>SEO 准备完成后开放</b>：移除访问门槛、取消 noindex、检查 robots.txt 和 canonical，再提交 Sitemap 到 GSC。

## 11. 面试表达：能力必须与实际完成情况一致

学习过程中可以先准确理解这些术语；只有亲自完成并验证后，才能把对应经历写成“独立完成”。

完成后可用的表达框架：

“我使用 WordPress 搭建企业展示型独立站，先在本地环境完成页面结构、主题和插件配置，再将网站迁移到 Linux VPS。服务器端部署 Nginx、PHP-FPM 和 MariaDB，配置域名 DNS、HTTPS、基础安全规则和备份，并完成上线验收。”

如果只完成 LocalWP，不要声称自己配置过 Linux、Nginx 或服务器安全；可以说“使用 LocalWP 完成本地 WordPress 建站，并正在实践 VPS 部署”。

面试时能够讲清楚：

- 为什么选择 WordPress；
- 本地开发与生产环境的区别；
- LEMP 各组件的职责和请求流向；
- 域名如何解析到服务器；
- HTTPS 为什么需要证书；
- 网站文件与数据库为什么要一起备份；
- 部署故障如何定位。

## 12. 学习原则

每次只学习一层：先画出组件位置，再理解它解决什么问题，再亲自执行，最后记录检查结果。不要背命令而不知道它在改什么。

本项目不是为了把自己包装成专业 DevOps 工程师，而是要获得真实、可验证的 WordPress 独立站从设计、本地开发到服务器部署上线的完整实践能力。

---

## 13. LocalWP 与云服务器：同一套网站，放在两台不同的“电脑”里

### A. 本地开发环境（现在）

<callout icon="🟦" color="blue_bg">
<b>你的实体电脑 = 硬件 + Windows。</b> LocalWP 在这台电脑上管理网站运行环境；浏览器访问 LocalWP 提供的本地域名，查看当前运行的网站。
</callout>

```txt
你的电脑（硬件 / Windows）
│
├── LocalWP（本地环境管理器）
│   ├── Web Server（Nginx 或其他配置）
│   ├── PHP / PHP-FPM（按 LocalWP 环境配置）
│   ├── Database（MySQL/MariaDB）
│   └── WordPress 网站文件与数据库
│       ├── WordPress 核心
│       ├── Theme / Elementor / Plugins
│       └── 页面内容、图片等
│
└── 浏览器
    └── 访问 LocalWP 分配的本地域名
        └── 显示当前运行的网站
```

补充理解：

- LocalWP 帮你把本地运行 WordPress 所需的环境组织起来，不是 WordPress 本身。
- 本地域名通常由 LocalWP 配置到本机的访问路径；它不是一个已经公开在互联网中的正式域名。
- 浏览器负责发起请求和呈现 HTML/CSS/JavaScript；WordPress 的 PHP 代码是在本地服务环境中执行的，不是在浏览器里执行。
- 主题和插件文件属于 WordPress 网站的一部分；它们会影响页面生成、后台编辑能力或前端功能。

### B. 云服务器生产环境（部署后）

<callout icon="🟩" color="green_bg">
<b>VPS = 另一台远程电脑。</b> 它有自己的 CPU、内存、磁盘和 Ubuntu 系统。你通过 SSH 管理它，访客通过域名访问它。
</callout>

```txt
你的电脑
├── SSH 客户端 / 终端（管理服务器）
└── 浏览器（访问网站）
        │
        │ pack4brand.com
        ▼
DNS（Cloudflare 将域名解析到目标 IP）
        │
        ▼
云服务器 VPS（远程电脑）
├── Ubuntu Linux（操作系统）
├── Nginx（接收网站请求）
├── PHP-FPM（执行 PHP）
├── MariaDB（保存结构化数据）
└── WordPress
    ├── Theme / Elementor / Plugins
    ├── 页面与文章
    └── 图片、字体等网站文件
        │
        ▼
Nginx 返回页面 → 访客浏览器显示
```

### C. 两种环境的对应关系

| 本地开发 | 云服务器 |
| --- | --- |
| 你的 Windows 电脑 | 云厂商机房里的 VPS |
| LocalWP | 自己安装、配置和维护运行环境 |
| LocalWP 管理的 Web Server | Nginx |
| LocalWP 管理的 PHP 环境 | PHP / PHP-FPM |
| LocalWP 管理的数据库 | MariaDB / MySQL |
| 本地 WordPress 文件和数据库 | 服务器上的 WordPress 文件和数据库 |
| LocalWP 本地域名 | 正式域名 + DNS + 公网 IP |
| 本地浏览器预览 | 访客通过互联网访问 |

\*\*核心结论：\*\*不是把 LocalWP 整个软件搬到云端，而是把 WordPress 网站文件和数据库迁移过去，并在 VPS 上准备好对应的运行环境。

---

## 14. 企业部署与多站点托管：不必一站一台服务器

### A. 企业服务器不一定是自购实体机器

<columns>
<column ratio="50">
<callout icon="☁️" color="blue_bg">
<b>云服务器</b>

向云厂商租用虚拟机或云资源。中小企业官网、独立站和不少生产业务都使用这种方式。
</callout>
</column>
<column ratio="50">
<callout icon="🖥️" color="gray_bg">
<b>独立物理服务器</b>

租用整台实体机器，或由企业自行购置和维护。适合对资源、隔离或基础设施有特殊要求的场景。
</callout>
</column>
</columns>

企业规模较大时，还可能增加负载均衡、监控告警、自动备份、测试环境、自动化发布、灾备和权限审计等机制。底层仍然是计算资源、操作系统、运行服务、应用和数据协同工作。

### B. 一台服务器可以托管多个网站

```txt
一台 VPS / 一台服务器
│
├── Nginx（根据访问域名分发请求）
│   ├── client-a.com  → 网站 A 文件 / PHP / 数据库 A
│   ├── client-b.com  → 网站 B 文件 / PHP / 数据库 B
│   └── client-c.com  → 网站 C 文件 / PHP / 数据库 C
│
└── 共享底层 CPU / RAM / SSD / 网络资源
```

Nginx 可以通过多个 server block（虚拟主机配置）识别不同域名，并把请求交给对应的网站目录或 PHP 运行配置。每个站点可以使用独立数据库和数据库用户。

### C. 什么时候共用，什么时候分开？

| 情况 | 常见做法 |
| --- | --- |
| 多个小型企业展示站、访问量不高 | 可以共用一台配置足够的 VPS |
| 某个网站流量明显较大 | 给它增加独立资源，必要时单独部署 |
| 客户之间有较高的安全或权限隔离要求 | 使用独立系统用户、容器、数据库权限或独立服务器 |
| 业务重要、不能轻易中断 | 增加备份、监控、冗余和灾备，不只依赖一台机器 |

\*\*注意：\*\*共用服务器不等于所有网站混在同一个目录、共用一个管理员账号或共用数据库账号。至少要做好站点目录、数据库、用户权限和配置隔离，并评估资源是否足够。

### D. 本次实践对应的能力边界

当前目标是一台 VPS 部署一个 Pack4Brand WordPress 网站，亲自完成运行环境配置、网站迁移、域名解析、HTTPS 和基础安全设置。它是企业部署原理的一个小型、可操作版本；暂时不需要搭建负载均衡或多服务器集群。
