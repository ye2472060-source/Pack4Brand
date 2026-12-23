# Pack4Brand Migration Status

Last reviewed: 2026-12-23  
Status: in progress; source Notion pages retained.

## Workspace rule
Pack4Brand's complete project workspace belongs in this repository. Notion should eventually retain a concise project dashboard, but source pages and attachments must remain until their repository copies are complete and verified. Do not delete source material during this migration.

## Website status reconciliation
- HTML pages are design prototypes, not the production website.
- Grok Bot recreated the website in WordPress using Elementor and Astra.
- A Local WP package was uploaded to the server via FTP.
- The server-side installation/site is not fully working; not all pages are complete.
- The user has not decided the long-term website/page-building route. Do not assume static HTML, WooCommerce, or another CMS/builder.
- The old WordPress.com staging and VPS/LEMP descriptions in the 2026-12-14 website notes are historical and must not guide current execution.

## Notion pages reviewed in this audit
| Notion source | Repository destination | Review result |
|---|---|---|
| AI 运营团队与角色组装路线图 | `docs/operations/ai-operations-roadmap.md` | Migrated; keep as target blueprint, not proof of deployed agents. Milo/Muse naming discrepancy remains unresolved. |
| 社媒运营资料库（2026-12-14） | `docs/operations/social-media-library.md` | Migrated; dated strategy/content snapshot. Old account schedules are stale. |
| 社媒运营日记 | `docs/operations/social-media-journal.md` | Migrated; visible operational entries end 2026-12-15. Current account state needs live verification. |
| 社媒策略审阅与主页进度规则更新 | `docs/operations/social-strategy-review.md` | Migrated; concise change-log record. |
| 业务模式与 AI 团队分工修订 | `docs/operations/business-model-and-ai-team.md` | Migrated; concise decision-history record. |
| WordPress 首页构建与设计上下文（2026-12-07） | Notion change-log record; page body is blank | No additional body content to migrate; retain as audit/history reference. |
| 90 天快速上线与自然流量增长计划 | `docs/operations/90-day-growth-plan.md` | Migrated; historical schedule and target, not current plan. |
| 网站设计与 WordPress 实施 | `docs/operations/website-design-and-wordpress.md` and duplicate `docs/website-build-and-deployment.md` | Both exports exist; first is the source-history record, second is a duplicate snapshot. Both now carry stale-state warnings. |

## Research attachments still pending
The following original Notion research assets were inspected but have not yet been uploaded and link-verified in this repository:
- `Competitor_Analysis.xlsx`
- `Keyword_Research.xlsx`
- `Keyword_Clusters.xlsx`
- `Source_Register.xlsx`
- `Market_Research.md`
- `Customer_Research.md`
- `SEO_Content_Strategy.md`
- `Executive_Summary.md`
- `DESIGN_-figma.md`

Their source page and attachments must remain intact until each copy is present in GitHub and opens correctly. See `docs/research/README.md`.

## Open checks
1. Verify current IG/FB profile, published posts, scheduled posts and account status before treating the social journal as active.
2. Confirm whether Milo and Muse refer to one role or separate roles.
3. Verify the Local WP server upload/install and page completion only when the user provides or authorizes access to the relevant environment.
4. Complete repository copies and link verification for all nine research deliverables.
5. After the audit is complete, prepare a Notion dashboard consolidation proposal. Do not delete or archive source pages without explicit approval.
