# Agent-assisted advertising operations

[Portfolio](https://github.com/a18382268044-arch/a18382268044-arch/blob/main/README.md) · [中文介绍](https://github.com/a18382268044-arch/a18382268044-arch/blob/main/README.zh-CN.md)

**Context:** growth operations at FigureLabs  
**My role:** growth lead; workflow design, business requirements, hands-on testing, and team instructions  
**Status:** used in day-to-day operations

## The problem

Campaign review, reporting, and updates require information from advertising platforms, analytics, and team documents. Repeating those steps across interfaces makes it harder to keep the reporting period, account coverage, and executed changes consistent.

## My approach

I used Codex, MCP connections, and platform APIs to connect business questions with concrete operations.

1. Define the account, object, reporting period, timezone, currency, and metric before querying.
2. Read campaign structure and performance to identify a specific action.
3. Specify the intended change clearly before execution.
4. Apply the requested update through the supported API.
5. Read the platform state back to confirm the result.
6. Include the relevant data in scheduled daily or weekly reporting.

For teammates, I documented how to connect using their own authorized accounts and verify access before working on campaigns.

## Work delivered

- Recurring reports combining Google and Meta advertising accounts.
- Campaign maintenance, including search keyword and copy updates and creator-ad geography and naming changes.
- Read-back checks following campaign changes.
- Reusable connection instructions for teammates.

## Reporting decisions

- Keep platform-attributed conversions separate from backend business totals.
- Show missing accounts as missing data.
- Compare the same account set and time window.
- Label metrics that use different definitions across platforms.
- Account for delayed conversion reporting when interpreting recent performance.

## Example request

> Summarize the last seven complete days for the selected advertising accounts. State the dates, timezone, and currency. Show spend, purchases, and cost per purchase by account. Identify missing data and keep platform attribution separate from backend totals. Return the review before making campaign changes.

## Outcome

The workflow supports recurring reporting and real campaign maintenance in everyday growth work. Its value is demonstrated by completed operations and checks of the resulting platform state.

---

## 中文摘要

我负责把增长需求转成明确的 Agent 操作流程：先确定账户和数据口径，再分析、执行，并回读平台状态确认结果。已经用于广告日报周报、关键词与文案修改、达人广告地域和命名调整，并整理为同事可复用的接入指引。

这个案例展示业务流程如何落地，以及执行结果如何核验。
