<!-- Source: Pack4Brand｜设计上下文规范 | Notion: https://www.notion.so/42ffe7f9df24816fa5d6cdcece96a97b | Exported: 2026-12-21T10:49:00.227Z -->

# Pack4Brand｜设计上下文规范

> Imported from Notion. This snapshot preserves Notion-flavored Markdown and embedded media references. For media, open the source Notion page if a notion-file-block reference cannot be rendered in GitHub.

> 状态：已定下来（作为当前建站基线）；具体像素比例与组件细节仍允许在 WordPress 中继续修订。<br />用途：供后续 AI / Agent 创建 Pack4Brand 内页时复用，避免每次重新解释品牌定位与视觉方向。

## 1. 品牌定位与表达边界

Pack4Brand 是面向 DTC 品牌及小型商家的中国定制包装供应服务。网站整体应像一个有设计感、能理解品牌需求的包装合作伙伴，而不是工厂黄页、B2B 目录或 SaaS 工具站。

- 目标客户：DTC 品牌、电商经营者、独立零售商及小型商家。
- 产品策略：前期以塑料包装为主，后续可逐步扩展纸袋、包装盒、邮寄袋等品类；按定制印刷能力组织产品。
- 履约表达：明确中国发货，不暗示海外本地生产或海外仓储。
- 语气：清晰、简洁、可信、友好、务实；避免工厂套话和夸张承诺。

## 2. 视觉识别

<b>核心风格：Playful Editorial Minimalism + Hand-drawn Packaging Illustration + Organic Pastel Color Blocking。</b>

英文关键词：playful editorial, hand-drawn line art, organic color blocking, asymmetric composition, tactile packaging photography, clean monochrome typography, contemporary brand studio, approachable B2B。

- 大面积白底、黑色文字构成基础画布。
- 淡紫、浅绿、粉、薄荷、奶油色以大块、不规则、像手工裁切纸片的方式出现。
- 不规则色块是主要视觉语言，不应被统一替换成标准矩形卡片或相同圆角。
- 手绘元素包括随手箭头、圈线、强调短线、包装上的简笔人物/图案；数量适中、分布自然，不要变成重复图标库。
- 图片要有真实包装的材质感；产品照片与手绘包装插画混合使用。
- 保持不对称、叠放、轻微旋转和不同图片比例，不要把所有模块规整成同一种卡片网格。

## 3. 设计变量

### 色彩（Figma DESIGN -[figma.md](http://figma.md) 为标准来源）

| Token | HEX | 用途 |
| --- | --- | --- |
| Primary / Ink | #000000 | 标题、正文、主按钮 |
| Canvas | #FFFFFF | 页面底色 |
| Hairline | #E6E6E6 | 细分隔线、输入框边框 |
| Surface Soft | #F7F7F5 | 轻量中性背景 |
| Block Lime | #DCEEB1 | 浅绿色故事色块 |
| Block Lilac | #C5B0F4 | 淡紫色故事色块 |
| Block Cream | #F4ECD6 | 奶油色故事色块 |
| Block Pink | #EFD4D4 | 粉色故事色块 |
| Block Mint | #C8E6CD | 薄荷绿色故事色块 |
| Block Coral | #F3C9B6 | 珊瑚色辅助块 |
| Block Navy | #1F1D3D | 深色故事块，谨慎使用 |
| Accent Magenta | #FF3D8B | 仅用于单点促销强调，避免滥用 |

首页截图/原型中出现过近似色值（例如 #E2D2F8、#EAF5B3），属于视觉采样近似；Figma 文档中的色值作为 token 基准。

### 字体

优先使用 figmaSans / figmaMono；没有字体文件时使用 Inter（或 Geist）/ JetBrains Mono（或 Geist Mono）替代。

| 层级 | 字号 | 字重 | 行高 | 字距 |
| --- | --- | --- | --- | --- |
| Display XL | 86px | 340 | 1.00 | -1.72px |
| Display LG | 64px | 340 | 1.10 | -0.96px |
| Headline | 26px | 540 | 1.35 | -0.26px |
| Card title | 24px | 700 | 1.45 | 0 |
| Body large | 20px | 330 | 1.40 | -0.14px |
| Body | 18px | 320 | 1.45 | -0.26px |
| Body small | 16px | 330 | 1.45 | -0.14px |
| Button / Link | 20px | 480 | 1.40 | -0.10px |
| Eyebrow | 18px mono | 400 | 1.30 | +0.54px |
| Caption | 12px mono | 400 | 1.00 | +0.60px |

浏览器字体不一定支持 Figma 的小数权重，优先保证视觉层级、字号和行高，不要为了适配模板而缩小标题或正文。

### 形状与间距

- Radius：2 / 6 / 8 / 24 / 32px；Pill 50px；圆形 9999px。
- Spacing：4 / 8 / 12 / 16 / 24 / 32 / 48 / 96px。
- 主按钮：黑底白字胶囊形，触控高度至少 44px。
- 输入框：白底、细浅灰边框、8px 圆角，内边距约 12–14px。
- 彩色区块：优先用不规则 clip-path、多层伪元素或不对称圆角；同一页面可变化轮廓，不要每块都复制同一个形状。

## 4. 首页模块顺序（当前基线）

1. Header：左侧 Logo，中部 Products / Solutions / Resources / About，右侧搜索与 Get a Quote。
2. Hero：左侧大标题和 CTA，右侧大幅包装实物图/手绘包装图，叠加不规则浅绿色底形。
3. Benefits：四项服务能力横向排列，线性图标与细分隔线。
4. Product Overview：较大的淡紫不规则介绍块 + 四个产品图块。
5. How It Works：左侧简介 + 四步流程，配彩色不规则图形与手绘图标。
6. Brand Showcase：浅绿色不规则文案块，与三张轻微旋转、白边框的图片交叠。
7. Materials & Finishes：三个不同轮廓的淡色大区块，文字简短，图形/图片突出。
8. Use Cases：Retail & Boutique、Ecommerce & DTC、Product & Food Brands 三类图片场景。
9. Why Pack4Brand：暖中性色不规则大面板，呈现合作过程和服务特点。
10. FAQ：左右分栏的编辑式布局，避免密集卡片。
11. CTA + Inquiry Form：淡紫色不规则 CTA 区块与询盘表单。
12. Footer：品牌、导航、订阅入口、社媒与法律链接。

## 5. 比例与响应式

- 桌面内容最大宽度约 1440px；1440px 视口两侧留白约 36px。
- Header：桌面约 74px，移动端约 66px。
- Hero：桌面约 47% 文案 / 53% 图片；图片要有足够视觉面积，但不能挤压标题。
- Product Overview：介绍块约 1.18fr，后接四个等宽产品列。
- Showcase：约 39% 文案 / 61% 图片，图片组可轻微覆盖文案块。
- FAQ：约 40% 简介 / 60% 问答。
- 桌面主要区块垂直间距约 68–96px。
- 移动端：Hero 单列；产品两列；流程两列；Use Cases 视宽度采用一至两列；FAQ 单列。保留不规则形状，但缩小轮廓幅度，避免裁切文字和按钮。

## 6. 图片与插画

- 主视觉/产品图：真实包装袋、纸袋、盒子、邮寄袋、软包装；柔和棚拍光线、干净背景、清晰材质。
- 插画方向：饮品/零售品牌常见的轻松手绘线条感，黑色不完美笔触、简单人物/小动物、包装上的手写短句、箭头和圈线。
- 避免过度光滑的 3D 渲染、通用企业图库、过度拥挤的拼贴。
- 当前原型裁切图只是占位素材，不得当作真实客户案例或已完成订单证明。

## 7. 文案与事实纪律

- 不得编造 MOQ、交期、价格、认证、材料性能、客户数量、客户案例或交付保证。
- Pack4Brand 不设全品类统一 MOQ。数量与单价取决于产品、尺寸、材料、印刷方式、生产路线和供应商；小批量可能采用数码印刷等方式，单价通常更高。客户给出需求后逐单匹配供应商并询价。
- 网站可使用「数百件至 50,000+ 件」作为宽泛的参考采购范围，但必须注明实际可行数量和价格因产品规格及生产方式而异；不得将其写成所有产品的保证起订量或固定承接上限。
- 不使用未经核实的 “100% eco-friendly”“FDA approved”“food safe” 等表述。
- 讲到发货/供应来源时应明确中国发货。
- 当前询盘表单与 Newsletter 只是视觉原型，正式上线前必须接入真实表单处理、邮件通知、隐私告知与反垃圾机制。

## 8. 后续页面制作规则

1. 先确定页面搜索意图、目标客户和页面任务，再决定模块结构。
2. 每页只设一个主要视觉焦点和一个主导色块；不同色块之间留白回到白色画布。
3. 复用同一套 Header、Footer、字体、色彩、按钮和插画语言。
4. 不要把每个页面都做成同一套三列卡片；优先考虑非对称、图片比例变化、叠放与视觉节奏。
5. 产品页应让产品图片获得足够面积；服务/流程页则用清晰的步骤和解释支撑信任。
6. 新增模块前先选择对应的 block color，再决定内容和布局。
7. 完成后检查桌面、平板、手机三种视口，并检查图片裁切、文字尺寸、留白、色块轮廓和 CTA 可用性。

## 9. 固定项与可调整项

<b>固定项：</b> 黑白基础画布、Figma 淡彩色系、黑色胶囊主按钮、大标题编辑式排版、不规则色块、非对称构图、手绘注释风格、中国发货的事实表达、友好务实的 B2B 语气。

<b>可调整项：</b> 每个色块的具体轮廓、单个模块比例、字号在层级体系内的光学微调、图片裁切与角度、手绘装饰数量、模块间距和不同页面的模块顺序。

首页当前仍有色块不够不规则、部分字体比例不完全契合等小问题；这些留待 WordPress 中结合真实模块再调整，不把当前原型像素视为最终定稿。

## 10. 当前 WordPress 构建状态

- 已将扩展版首页导入 WordPress 私有预览站，作为第一版可编辑构建基线。
- WordPress 预览站不是正式站；正式域名 [pack4brand.com](http://pack4brand.com) 已上线占位站（2026-12-13），WordPress 正式站待关键词调研后建。
- WordPress 导入报告：1 个页面、268 个区块、0 内容丢失、0 缺失图片源、0 未解析站内链接；质量检查仍有 HTML fallback / core HTML block 类警告，后续应在 WordPress 编辑器内检查。
- 当前表单和订阅尚未连接；图片仍需逐步替换为正式素材。
- 之后新增页面应先读取本上下文，再按该页任务扩展；不要把未核实供应链能力写成事实。

WordPress 预览地址：[https://insightful-fan-post.wpcomstaging.com/?share=036d7c6331400ddd37084e97c013a9a2962a892f7140da5182a2dc2239dc67a5](https://insightful-fan-post.wpcomstaging.com/?share=036d7c6331400ddd37084e97c013a9a2962a892f7140da5182a2dc2239dc67a5)
