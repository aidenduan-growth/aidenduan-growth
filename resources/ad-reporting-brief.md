# Advertising reporting brief and execution handoff

[Operations case](../case-studies/agent-assisted-ad-operations.md) · [Materials](./README.md) · [中文](#中文)

A reusable portfolio version of the reporting requirements. It defines a useful output without including live account identifiers or business results.

## Scope before analysis

| Item | Requirement |
| --- | --- |
| Accounts | State the selected accounts and report any missing coverage |
| Period | Use an explicit date range and comparison period |
| Time | State the business timezone and retrieval time |
| Currency | Label each source currency; explain any conversion |
| Clicks | Distinguish Google advertising clicks from Meta link clicks |
| Purchases | Name the source and attribution definition |
| Acquisition cost | State which purchase count is used in the denominator |
| Backend outcomes | Review separately from platform-attributed conversions |
| Recent data | Note that delayed reporting can change recent conversion totals |

## Output structure

1. **Scope:** accounts, dates, timezone, currency, retrieval time, and coverage gaps.
2. **Account view:** spend, the relevant traffic measure, attributed purchases, and the corresponding cost per purchase.
3. **Comparison:** comparable account coverage and dates; explain what changed.
4. **Interpretation:** observations, possible explanations, and what still needs checking.
5. **Next actions:** a specific campaign, audience, keyword, or creative review to carry out.

Cross-platform totals need clear labels. Adding attributed purchases from separate platforms does not produce a deduplicated backend customer total.

## Example request

> Review the selected advertising accounts for the last seven complete days. State the exact dates, timezone, currencies, and retrieval time. Compare the same account set with the previous seven days. Show spend, the defined click metric, attributed purchases, and cost per purchase by account. Flag missing coverage and delayed conversion reporting. Keep backend business totals separate. Explain the evidence for each proposed action and return the review before making campaign changes.

## Handoff from analysis to an operation

| Field | What to record |
| --- | --- |
| Requested change | The specific object and field to update |
| Reason | The finding or business request behind it |
| Current state | The relevant configuration before the update |
| Intended state | The exact expected value or rule |
| Execution result | Whether the platform accepted the update |
| Verification | The resulting state returned by the platform |
| Remaining work | Checks or updates that could not be completed |

For a naming or geography task, the completed output includes the updated settings and a read-back result. For a budget proposal that has not been executed, the output stays a proposal.

## 中文

# 广告报表需求与执行交接

这是实际报表要求的可复用作品集版本，不包含实时账户标识或业务结果。

### 取数前明确

- 账户范围，以及哪些账户缺失。
- 明确的日期与对比周期。
- 业务时区、取数时间和币种。
- 点击、购买及单次购买成本的定义和来源。
- 平台归因与自建后台业务总量分别查看。
- 近期转化可能回补，跨平台归因可能重复。

### 输出结构

范围说明 → 分账户指标 → 同口径对比 → 观察与待核事项 → 有依据的下一步动作。

不要把各平台归因购买相加后当成已去重的真实客户总量。

### 可以直接使用的请求

> 复盘选定广告账户最近七个完整自然日的表现。列出具体日期、时区、币种和取数时间，与前七天相同账户范围对比。分账户展示花费、定义明确的点击、归因购买和对应的单次购买成本。注明缺失账户和可能回补的转化。后台业务总量单独查看。每项建议说明依据，先返回分析，再进行广告修改。

### 从分析交接到执行

记录需要修改的对象与字段、原因、当前状态、预期状态、平台执行结果、回读结果和未完成事项。

例如，命名或地域调整需要有修改后的状态与核验结果；尚未执行的预算方案保持为建议，不写成已经完成。
