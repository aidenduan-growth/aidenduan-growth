# AI Agent-assisted advertising operations

[Portfolio](../README.md) · [All cases](./README.md) · [中文](#中文)

**FigureLabs · Growth Lead · Business requirements, workflow design, execution, and verification**  
**Status:** used for recurring reporting and campaign maintenance

## The operating problem

Daily advertising work spans account reviews, search campaigns, creator ads, analytics, and recurring reports. An answer to a business question is only useful if the account, date range, and metric are clear, and if a requested change can be checked after execution.

I used Codex, MCP connections, and platform APIs to support these operations. The workflow combines business judgment with concrete platform actions.

## Example 1 · Recurring cross-platform reporting

The reporting work brings Google and Meta advertising results into a consistent daily review. The actual report workflow includes the business date, retrieval time, timezone, currency, account coverage, a comparison with the previous period, and explanations of metric differences.

A key decision was to preserve source definitions. Google advertising clicks and Meta link clicks are labeled separately. Platform-attributed purchases are reviewed separately from backend business totals, and recent conversion reporting can be updated later.

The deliverable is a recurring report that makes its coverage and interpretation explicit, rather than presenting an unexplained combined total.

[Open the reusable reporting brief →](../resources/ad-reporting-brief.md)

## Example 2 · Campaign maintenance with a defined change

| Operation carried out | What was checked before execution | How completion was checked |
| --- | --- | --- |
| Search-ad copy and supporting links | The ad's intent, dynamic text, and the relevant product offer | Read the updated assets and platform approval state |
| Keyword-language cleanup | Whether the record was a positive or negative keyword, its language, and the intended campaign scope | Read back the relevant keyword state |
| Creator-ad geography updates | The campaign, ad sets, existing targeting, and approved geography | Compare the resulting geography and associated names |
| Creator-ad naming cleanup | Existing items, the required date/creator format, and duplicated suffixes | Confirm each updated name against the requested rule |

These are configuration and maintenance outcomes. Their completion does not itself establish an improvement in advertising returns.

## Example 3 · Handle partial completion accurately

A creator-ad renaming task encountered Meta rate limits during the final aggregate check. The work retained the per-item save and verification record and reported that the aggregate reread remained incomplete.

This distinction matters: a tool request, a successful save, and a completed follow-up check are different states. The workflow should report which one has been reached.

## My working sequence

1. Translate the business request into an account, object, field, and reporting basis.
2. Read the current state before deciding on the change.
3. Specify the action and record the relevant previous state.
4. Execute the supported update.
5. Read the result back and compare it with the intended state.
6. Report completed work, remaining checks, and any platform limitations.

I also prepared connection instructions so teammates could repeat the setup using their own authorized accounts.

## Deliverables and limits

Delivered work includes recurring reports, campaign-copy and keyword maintenance, creator-ad updates, verification steps, and teammate setup instructions. No time-saving percentage or acquisition uplift is claimed here.

## 中文

# Agent 辅助广告运营

**我的职责：**把业务要求变成明确的流程，参与执行、核验，并整理同事可复用的接入说明。  
**状态：**已经用于日常报表与广告维护。

### 具体经历一：跨平台日报

将 Google 与 Meta 的广告数据整理为持续的日报，明确业务日期、取数时间、时区、币种、账户覆盖、环比和指标差异。

例如，Google 的广告点击与 Meta 的链接点击分别标注；平台归因购买与自建后台业务总量分开看；近期转化可能后续回补。交付重点是让报表的范围和口径可以判断。

[打开报表需求模板](../resources/ad-reporting-brief.md#中文)。

### 具体经历二：广告修改与回读

实际工作包括：

- 检查动态文案和活动表达，修改搜索广告及附加链接，再读取保存后的内容与审核状态。
- 清理语言不符合投放要求的关键词；先区分正向词、否定词及其状态，再决定是否修改。
- 核对达人广告的真实地域设置，按已确认范围调整，并同步对应命名。
- 统一日期与创作者账号的命名方式，处理复制后缀，并逐项确认保存结果。

这些结果证明配置工作完成，不直接等于广告回报提升。

### 具体经历三：如实交代未完成的核验

一次达人广告命名整理在最后的整表复查遇到 Meta 限流。保留逐项保存和核验记录，同时说明整表回读仍有待完成，避免把“请求已发出”“修改已保存”和“全部核验完成”混为一谈。

### 工作流程与交付

明确业务请求和数据口径 → 读取当前状态 → 确定具体修改 → 执行 → 回读比较 → 交代完成项与剩余事项。

已交付的工作包括日报、文案与关键词维护、达人广告配置、核验流程及团队接入说明。节省工时和获客提升尚未在这里量化。
