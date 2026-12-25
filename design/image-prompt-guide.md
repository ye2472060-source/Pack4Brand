# Pack4Brand 素材提示词规范

更新：2026-12-26。依据：[design-system.md](design-system.md)、[page-specifications.md](page-specifications.md) 及 Avery 2026-12-26 定调。本文件只管做素材用的提示词；视觉基准以 design-system.md 为准，冲突时改本文件。

## 总则（所有素材）

- **统一公式：白底 + 彩色色块 + 产品图 + 适当黑色手绘线条/图标。**
- **颜色不变，风格可变，且仅色块风格可变。** 色块只能用下表选定色；色块的表现形式（纯色不规则、水墨晕染、拼贴纸片等）按场景变，颜色本身不许漂移、不许新增色系。
- 清新明亮、白底黑字为画布；淡彩以大块出现，不做标准矩形卡片/统一圆角。
- 产品图可印 logo，也可印随机好看的图案；定制印刷文字必须像印在袋面上，不能有贴纸感（标签贴纸产品本身除外）。
- 黑色手绘可爱线条或图标适当点缀：随手箭头、圈线、强调短线、小图标；适中分布，不做重复图标库，不喧宾夺主。
- **Logo 定版（2026-12-15）**：倾斜信封袋图标 + 斜体 P；「Pack4」黑粗体、「Brand」浅紫；图标高度与字高一致。出现时小尺寸、自然印在包装上或放左上角（约图宽 10%）。不得凭印象重绘；购物袋图标 + 深紫是错版。
- 不加水印。AI 图只作概念/灵感展示，不伪装真实样品或客户案例。
- 禁用早期深青配色（已否决）；禁用九宫格/六宫格裁开的单图。

### 选定色表（唯一色源）

| Token | HEX | 用途 |
|---|---|---|
| Ink | #000000 | 标题、正文、手绘线条、主按钮 |
| Canvas | #FFFFFF | 白底画布 |
| Hairline | #E6E6E6 | 分隔线、边框 |
| Surface Soft | #F7F7F5 | 中性背景 |
| Block Lime | #DCEEB1 | 浅绿故事块 |
| Block Lilac | #C5B0F4 | 淡紫故事块（Brand 紫同系） |
| Block Cream | #F4ECD6 | 奶油故事块 |
| Block Pink | #EFD4D4 | 粉色故事块 |
| Block Mint | #C8E6CD | 薄荷故事块 |
| Block Coral | #F3C9B6 | 珊瑚辅助块 |
| Block Navy | #1F1D3D | 深色块，谨慎用 |
| Accent Magenta | #FF3D8B | 仅单点强调，一张图最多一处 |

截图采样近似色（如 #E2D2F8、#EAF5B3）不是标准值，以上表为准。

### CTA 规则

- **网站**：统一用定好的样式——黑底白字胶囊按钮（Pill 50px、触控高度 ≥44px），文案如 Get a Quote。素材图本身不烘焙按钮，按钮由页面代码渲染；banner 构图预留 CTA 位置即可。
- **社媒图**：不加 CTA 按钮/贴纸式行动号召，CTA 只写在文案里。
- **产品图**：不加 CTA。

---

## ① 网站风格

网站色块规则：**统一纯色不规则色块做产品下层，白底做上层/画布**——即产品压在纯色不规则色块上，色块之外回到白底；一页一个主导色块，块间留白。色块轮廓可变（手工裁切纸片式、不对称圆角、clip-path 不规则形），但必须是纯色平涂，不用水墨/渐变/纹理。构图非对称、叠放、轻微旋转，图片比例 varied，不做全站同一种卡片网格。字体 Inter/Geist + Mono eyebrow（页面渲染，不进生图提示词）。

### 提示词模板（中文）

```
Pack4Brand 网站素材图，纯白背景，[产品：如白色快递袋/牛皮纸购物袋/彩盒/标签贴纸] 居中偏右，
产品下层垫一块纯色不规则色块（手工裁切纸片形状，[选定色：浅绿 #DCEEB1]，平涂无渐变），
色块之外全部留白；产品表面自然印有小尺寸 logo 或简洁好看的随机图案，印刷感真实、非贴纸感；
点缀少量黑色手绘线条（随手箭头/圈线/小星星），清新明亮，编辑式极简排版，
真实包装材质感，柔和自然光，构图非对称、产品轻微旋转，画面呼吸感强，无文字，无水印，无按钮
```

### Prompt template (EN)

```
Website asset for Pack4Brand, pure white background, [product: white mailer bag / kraft shopping bag / printed box / custom labels] placed center-right,
a single flat solid-color irregular organic shape behind the product as the lower layer (hand-cut paper look, [selected color: lime #DCEEB1], flat fill, no gradient),
everything outside the color block stays clean white; small logo or a simple pretty pattern naturally printed on the packaging surface, realistic print, not a sticker look;
a few cute black hand-drawn doodle lines (casual arrow, circle, sparkle), fresh and bright, playful editorial minimalism,
real packaging material texture, soft natural light, asymmetric composition, slight rotation, generous negative space, no text, no watermark, no button
```

### 负面提示词

```
深青色，暗色背景，渐变色块，水墨纹理，标准矩形卡片，统一圆角网格，过度光滑3D，企业图库感，
拥挤拼贴，贴纸感logo，大logo，水印，文字，按钮，CTA贴纸，低清，变形产品，购物袋图标，深紫logo
dark teal, dark background, gradient block, watercolor texture, uniform rounded cards, grid layout,
overly smooth 3D render, corporate stock photo, cluttered collage, sticker-like logo, oversized logo,
watermark, text, button, CTA badge, low quality, distorted product, shopping-bag icon, deep purple logo
```

### 色值表（网站）

| 角色 | HEX |
|---|---|
| 画布白底 | #FFFFFF |
| 文字/线条/按钮 | #000000 |
| 主导色块（每页选一） | #DCEEB1 / #C5B0F4 / #F4ECD6 / #EFD4D4 / #C8E6CD / #F3C9B6 |
| 深色块（谨慎） | #1F1D3D |
| 单点强调 | #FF3D8B |
| 分隔/边框 | #E6E6E6 |
| 中性背景 | #F7F7F5 |

---

## ② 社媒风格

社媒色块规则：**白底 + 选定色色块，色块风格可自由变**——可用水墨风多色搭配、拼贴纸片、晕染、撕纸边缘等风格做底或做装饰，但颜色只能取选定色表，不新增色系。产品图可印 logo 或随机好看图案；黑色手绘可爱线条/图标适当点缀。**图上不加 CTA**，行动号召只进文案。

### 社媒专用生图规则（2026-12-13 至 12-15 调定，单独一份）

1. 尽量不用字；带字图约占 20%。
2. 用字以英文为主、多手写体、随意一点，不要工整排版感。
3. 产品摆放有随意感，不要整齐陈列、不要目录感。
4. 不加水印。
5. 多用自己 logo，自然印在包装上；logo 放左上角时小尺寸（约图宽 10%，final-05 尺寸方向；final-02 那种大 logo 已否定）。
6. 图上加黑色手绘线条呼应 logo。
7. 定制印刷文字必须印在袋面上，不能贴纸感（标签贴纸产品本身除外）。
8. 清新明亮、白底为主，色块用选定色、风格可变（水墨多色/拼贴/晕染均可）。
9. 九宫格/六宫格裁开单图质量差，全部不用；每张图独立生成。
10. 先小样审核再批量：新视觉方向先做 1–2 条看效果，不直接排一批。
11. AI 图只作概念/灵感展示，不伪装真实样品/客户案例；不写未核实说法（如 Sustainable Packaging、100% Recyclable、Fast Turnaround）。
12. 品类信号多品类分散（食品/咖啡、服装、首饰、蜡烛家居、宠物、文具礼品等场景轮换），不以护肤为主；气泡袋/气柱袋默认降优先级，内容优先常规体积的定制印刷包装。
13. 每条一个 CTA 写在文案里；图上不加 CTA 按钮。公开联系：hello@pack4brand.com、WhatsApp +86 19527788947、pack4brand.com（文案内）。
14. 出图前逐项核对定版 logo（倾斜信封袋 + 斜体 P、Pack4 黑、Brand 浅紫），不得凭印象重绘。

### 提示词模板（中文）

```
Pack4Brand 社媒图（IG/FB，1:1 或 4:5），清新明亮白底，
[选定色：淡紫 #C5B0F4 + 奶油 #F4ECD6] 色块以[水墨晕染/拼贴纸片/撕纸边缘]风格做底或装饰，颜色只用选定色，
[产品：定制印刷快递袋/纸袋/彩盒/标签贴纸] 随意摆放、轻微倾斜，表面自然印小尺寸 logo 或好看的随机图案，
印刷感真实非贴纸感；黑色手绘可爱线条点缀（箭头/圈线/小图标）呼应 logo；
[无字 / 少量英文手写字：如 your brand here]，无水印，无CTA按钮，呼吸感强，留白不超过约40%
```

### Prompt template (EN)

```
Social media image for Pack4Brand (IG/FB, 1:1 or 4:5), fresh bright white background,
selected-color blocks ([lilac #C5B0F4 + cream #F4ECD6]) in [watercolor ink wash / torn-paper collage / soft bleed] style as backdrop or decoration, colors strictly from the palette,
[product: custom printed mailer bag / paper bag / printed box / labels & stickers] casually placed with slight tilt, small logo or a pretty random pattern naturally printed on the surface,
realistic print, not a sticker look; cute black hand-drawn doodle lines (arrow, circle, tiny icons) echoing the logo;
[no text / a few casual handwritten English words: e.g. your brand here], no watermark, no CTA button, airy composition, negative space under ~40%
```

### 负面提示词

```
深青配色，暗沉背景，新增色系，整齐陈列，目录感，大logo，购物袋图标，深紫logo，贴纸感印刷，
水印，CTA按钮，促销贴纸，工整排版文字，中文文字，拥挤拼贴，过度光滑3D，护肤品主导画面，
气柱袋/气泡袋特写，未核实宣传语，低清，变形产品
dark teal palette, dull background, off-palette colors, neat grid display, catalog look, oversized logo,
shopping-bag icon, deep purple logo, sticker-like print, watermark, CTA button, promo badge,
typeset text block, Chinese text, cluttered collage, overly smooth 3D, skincare-dominated scene,
air-column bag close-up, unverified claims, low quality, distorted product
```

### 色值表（社媒）

| 角色 | HEX |
|---|---|
| 白底 | #FFFFFF |
| 手绘线条/文字 | #000000 |
| 色块（可多色搭配，风格可变） | #DCEEB1 / #C5B0F4 / #F4ECD6 / #EFD4D4 / #C8E6CD / #F3C9B6 |
| 深色块（谨慎） | #1F1D3D |
| 单点强调 | #FF3D8B |

---

## ③ 网站产品图 / Banner 风格

产品图规则：白底上层 + 纯色不规则色块下层（同网站风格），产品是唯一主角，面积给足；可印 logo 或随机好看图案；黑色手绘线条只做少量点缀，不抢产品。**产品图不加 CTA、不加文字、不加水印。**
Banner 规则：横版大图，左文案右图或图压色块的编辑式构图（参照首页 Hero：约 47% 文案 / 53% 图片，产品叠不规则浅色底形）；文案与 CTA 按钮由页面渲染，生成图只出产品+色块+留白，预留文案/CTA 位置，不把文字和按钮烘焙进图。

### 提示词模板（中文）

产品图：
```
Pack4Brand 网站产品图，纯白背景，[产品单品/组合：如白色定制印刷快递袋] 大面积居中，
下层垫一块纯色不规则色块（[选定色：薄荷 #C8E6CD]，平涂无渐变，手工裁切纸片轮廓），色块外全白，
产品表面自然印小尺寸 logo 或简洁随机图案，真实材质与印刷感，非贴纸感，
极少量黑色手绘小线条点缀，柔和自然光，轻微旋转的随意感，无文字，无水印，无按钮，无CTA
```

Banner：
```
Pack4Brand 网站横版 banner 图（16:6 左右），纯白背景，右侧大面积[产品组合]叠在纯色不规则色块上
（[选定色：浅绿 #DCEEB1] 平涂，手工裁切轮廓），左侧留白预留标题与黑底白字胶囊按钮位置（不生成文字和按钮），
产品印小 logo 或好看随机图案，少量黑色手绘箭头/圈线点缀，清新明亮编辑式排版，非对称构图，无文字，无水印
```

### Prompt template (EN)

Product image:
```
Website product image for Pack4Brand, pure white background, [single product / set: white custom printed mailer bag] large and centered,
one flat solid-color irregular shape as the lower layer behind it ([selected color: mint #C8E6CD], flat fill, hand-cut paper silhouette), white everywhere else,
small logo or simple random pattern naturally printed on the product, real material and print texture, not a sticker look,
minimal black hand-drawn doodle accents, soft natural light, slight casual tilt, no text, no watermark, no button, no CTA
```

Banner:
```
Wide website banner image for Pack4Brand (~16:6), pure white background, large [product set] on the right layered over a flat solid-color irregular shape
([selected color: lime #DCEEB1], flat fill, hand-cut silhouette), clean white space on the left reserved for headline and black pill CTA button (do not render text or button),
small logo or pretty random pattern printed on products, a few black hand-drawn arrows/circles, fresh bright editorial layout, asymmetric, no text, no watermark
```

### 负面提示词

```
文字，标题字，按钮，CTA，水印，价格标签，促销角标，渐变，水墨纹理，暗背景，深青色，
标准矩形卡片，贴纸感logo，大logo，购物袋图标，深紫，拥挤拼贴，过度光滑3D，变形，低清
text, headline lettering, button, CTA, watermark, price tag, promo badge, gradient, watercolor texture,
dark background, dark teal, uniform rounded card, sticker-like logo, oversized logo, shopping-bag icon,
deep purple, cluttered collage, overly smooth 3D, distorted product, low quality
```

### 色值表（产品图 / Banner）

| 角色 | HEX |
|---|---|
| 白底/留白区 | #FFFFFF |
| 产品下层色块（选一） | #DCEEB1 / #C5B0F4 / #F4ECD6 / #EFD4D4 / #C8E6CD / #F3C9B6 |
| 手绘线条 | #000000 |
| CTA 按钮（页面渲染，黑底白字胶囊） | #000000 底 / #FFFFFF 字 |
| 单点强调 | #FF3D8B |

---

## 出图前核对清单

1. 颜色只用了选定色表？色块风格对场景（网站纯色不规则 / 社媒可水墨多色）？
2. 白底在上层、色块在产品下层（网站/产品图/banner）？
3. Logo 是定版（倾斜信封袋 + 斜体 P、Pack4 黑、Brand 浅紫、小尺寸）？印刷感非贴纸感？
4. 黑色手绘线条适量、不抢产品？
5. CTA：网站按钮由页面渲染；社媒图、产品图无 CTA？
6. 无水印、无未核实宣传语、AI 图不冒充真实样品/客户案例？
