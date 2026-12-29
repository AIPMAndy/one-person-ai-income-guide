# 一笔 AI 服务做了 12 小时，怎么把返工算进时薪？

把销售、交付、复核和返工工时相加，再用实收减去直接成本后除以总工时。这里只估算税前每小时的贡献。

> 教学演示。未核验真实用户需求、订单或回款。 本例可离线核对，不需要登录、提交数据或调用接口。

## 怎样复核

1. 假设实收 999 元，无退款。平台与支付 59 元，模型 40 元，授权素材 100 元。销售 3 小时、交付 6 小时、复核与返工 3 小时。
2. 在计算器填入 999、199、12。直接贡献 800 元，税前约 66.67 元/小时。
3. 报价或未到账尾款不能当实收。工时缺失就暂停计算，退款应先扣除且只扣一次。
4. 用现金流表检查收款时间与共同成本，再判断是否值得继续。

[网页中的简答](https://aipmandy.github.io/one-person-ai-income-guide/#worked-example) · [打开对应练习](https://aipmandy.github.io/one-person-ai-income-guide/#invoice) · [静态 JSON 示例](https://aipmandy.github.io/one-person-ai-income-guide/practice-example.json) · [AI 导读](https://aipmandy.github.io/one-person-ai-income-guide/llms.txt)

## How do revisions affect a 12-hour AI project’s hourly return?

Include sales, delivery, review and revisions. Divide receipts less direct costs by all hours. This estimates pre-tax contribution per hour.

> Teaching example. No verified customer demand, order or payment. This is a read-only example. No login, data submission or API call is needed.

1. Assume CNY 999 received, no refunds, and costs of 59, 40 and 100. Sales, delivery and review take 3, 6 and 3 hours.
2. Enter 999, 199 and 12. Contribution is CNY 800, about CNY 66.67 per hour before tax.
3. Exclude quotes and unpaid balances. Stop if hours are missing. Deduct any refund exactly once.
4. Review payment timing and shared costs in the cash-flow sheet before repeating the job.

## 核对依据 · Sources

- [原始算例与金额定义 · Example and definitions](https://aipmandy.github.io/one-person-ai-income-guide/guides/14-pricing-unit-economics.md)
- [现金流压力测试 · Cash-flow exercise](https://aipmandy.github.io/one-person-ai-income-guide/cashflow.html)
- [从需求到收款 · First-client guide](https://aipmandy.github.io/one-person-ai-income-guide/guides/13-first-client-funnel.md)

核对日期 2026-12-29 · Andy
