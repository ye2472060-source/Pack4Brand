# 设计规范

更新：2026-12-25。定位与文案口径见 [../README.md](../README.md)，本文件只管视觉。

## 风格

**Playful Editorial Minimalism + Hand-drawn Packaging Illustration + Organic Pastel Color Blocking。**
像有设计感的品牌合作伙伴，不像工厂黄页、B2B 目录或 SaaS 工具站。

- 白底黑字为画布；淡彩色以大块不规则、手工裁切纸片式出现，不统一成标准矩形卡片/相同圆角
- 手绘元素：随手箭头、圈线、强调短线、黑色不完美线条；适中分布，不做成重复图标库
- 非对称、叠放、轻微旋转、图片比例 varied；不要全站同一种卡片网格
- 产品图要有真实包装材质感，照片与手绘插画混用；避免过度光滑 3D、通用企业图库、拥挤拼贴
- 原型裁切图是占位素材，不得当真实客户案例

## 色彩 Token（仓库基准值）

| Token | HEX | 用途 |
|---|---|---|
| Ink | #000000 | 标题、正文、主按钮 |
| Canvas | #FFFFFF | 页面底色 |
| Hairline | #E6E6E6 | 分隔线、输入框边框 |
| Surface Soft | #F7F7F5 | 中性背景 |
| Block Lime | #DCEEB1 | 浅绿故事块 |
| Block Lilac | #C5B0F4 | 淡紫故事块 |
| Block Cream | #F4ECD6 | 奶油故事块 |
| Block Pink | #EFD4D4 | 粉色故事块 |
| Block Mint | #C8E6CD | 薄荷故事块 |
| Block Coral | #F3C9B6 | 珊瑚辅助块 |
| Block Navy | #1F1D3D | 深色块，谨慎用 |
| Accent Magenta | #FF3D8B | 仅单点强调 |

截图采样近似色（如 #E2D2F8、#EAF5B3）不是标准值，以上表为准。禁用早期深青配色（已否决）。

## 字体

Inter（或 Geist）+ JetBrains Mono（或 Geist Mono）作 eyebrow/caption。

| 层级 | 字号 | 字重 | 行高 |
|---|---|---|---|
| Display XL | 86px | 340 | 1.00 |
| Display LG | 64px | 340 | 1.10 |
| Headline | 26px | 540 | 1.35 |
| Card title | 24px | 700 | 1.45 |
| Body large | 20px | 330 | 1.40 |
| Body | 18px | 320 | 1.45 |
| Body small | 16px | 330 | 1.45 |
| Button/Link | 20px | 480 | 1.40 |
| Eyebrow | 18px mono | 400 | 1.30 |
| Caption | 12px mono | 400 | 1.00 |

浏览器不支持小数权重时优先保证层级、字号、行高，不为适配模板缩小标题。

## 形状与间距

- Radius：2 / 6 / 8 / 24 / 32px；Pill 50px；圆形 9999px
- Spacing：4 / 8 / 12 / 16 / 24 / 32 / 48 / 96px
- 主按钮：黑底白字胶囊，触控高度 ≥44px
- 输入框：白底、浅灰边框、8px 圆角、内边距 12–14px
- 彩色区块用不规则 clip-path / 多层伪元素 / 不对称圆角，每块轮廓可变

## Logo（2026-12-15 定版）

倾斜信封袋图标 + 斜体 P；「Pack4」黑粗体、「Brand」浅紫；图标高度与字高一致。
社媒图上放左上角、小尺寸（约图宽 10%），黑色手绘线条呼应 logo；定制印刷文字须印在袋面、不能有贴纸感（标签贴纸产品本身除外）。
每次出图前核对定版 logo，不得凭印象重绘（购物袋图标+深紫是错版）。
Logo 源文件待 Avery 上传 → [../assets/asset-library.md](../assets/asset-library.md)。

## 固定项 / 可调整项

固定：黑白画布、淡彩色系、黑色胶囊按钮、大标题编辑排版、不规则色块、非对称构图、手绘注释、中国发货如实表达、友好务实语气。
可调：色块轮廓、模块比例、字号光学微调、图片裁切角度、手绘装饰数量、模块间距与顺序。

## 页面制作规则

1. 先定搜索意图、目标客户、页面任务，再定模块
2. 每页一个视觉焦点 + 一个主导色块，块间留白回到白画布
3. 复用同一套 Header/Footer/字体/色彩/按钮/插画语言
4. 产品页给图片足够面积；流程页用步骤与解释支撑信任
5. 完成后查桌面/平板/手机三视口：裁切、字号、留白、色块轮廓、CTA 可用性
