# GPT-6｜Pack4Brand WordPress 首页构建与设计上下文

> Migrated from Notion: https://app.notion.com/p/42ffe7f9df24811ba446f50a7728592f?pvs=204
> Source page ID: 42ffe7f9-df24-811b-a446-f50a7728592f
> Original Notion block markup and file references are preserved where present. Open the source link for media that GitHub cannot render.

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/42ffe7f9df24811ba446f50a7728592f as of 2026-12-07T07:15:50.616Z:
<page url="https://app.notion.com/p/42ffe7f9df24811ba446f50a7728592f">
<ancestor-path>
<parent-data-source url="collection://42dfe7f9-df24-81ef-9945-000b3e4849ed" name="AI修改日记"/>
<ancestor-2-database url="https://app.notion.com/p/42dfe7f9df248181a0aac8a8ee0468dd" title="AI修改日记"/>
<ancestor-3-page url="https://app.notion.com/p/430fe7f9df24810b8497d2e0f33e0055" title="修改记录"/>
<ancestor-4-page url="https://app.notion.com/p/430fe7f9df24811faa5fd91cb2fec22a" title=""/>
<ancestor-5-page url="https://app.notion.com/p/430fe7f9df248186913cf0cd3d75b728" title=""/>
<ancestor-6-page url="https://app.notion.com/p/430fe7f9df2481a6a957fbb2c6092719" title="系统后台"/>
</ancestor-path>
<properties>
{"date:日期:is_datetime":0,"date:日期:start":"2026-12-07","url":"https://app.notion.com/p/42ffe7f9df24811ba446f50a7728592f","修改者":"GPT-6","改了什么":"创建 WordPress 私有预览站并导入 Pack4Brand 扩展版首页；在 Pack4Brand 类目下新增 GPT-6\\_Pack4Brand\\_设计上下文规范；更新项目主页与项目看板下一步。","条目":"GPT-6｜Pack4Brand WordPress 首页构建与设计上下文","涉及页面":"项目主页\\_Pack4Brand；Pack4Brand；GPT-6\\_Pack4Brand\\_设计上下文规范；WordPress 预览站 259522488"}
</properties>
<iconMetadata>null</iconMetadata>
<blank-page>This page is blank and has no content.</blank-page>
</page>

<parent-data-source-schema url="collection://42dfe7f9-df24-81ef-9945-000b3e4849ed">
The SQLite table definition for this page's parent data source. Use these column names and option values to set this page's properties, create sibling pages, or query the data source.
Rows mode can also query it: it takes structured filters and sorts, returns up to 100 rows, and keeps mentions, links, and formatting in property values.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://42dfe7f9-df24-81ef-9945-000b3e4849ed" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"涉及页面" TEXT,
	"改了什么" TEXT,
	"修改者" TEXT,
	"date:日期:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:日期:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:日期:is_datetime" INTEGER, -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
	"条目" TEXT
)
</sqlite-table>
</parent-data-source-schema>
