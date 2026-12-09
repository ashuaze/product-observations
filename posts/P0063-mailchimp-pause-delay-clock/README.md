# P63｜Mailchimp 暂停流程：停止推进，等待仍可能到期

- 稳定编号：P0063；原期号：P63
- 日期：2026-12-09（Asia/Shanghai）
- 研究主题：产品如何让用户理解自动化何时会行动、何时会停止？（P0062–P0068）
- 内容类型：短观察；英文与中文各 3 条
- 读者价值：区分暂停执行与冻结剩余等待，并在恢复前审查已到期的等待条件及下一步动作。

## 观点总结

Mailchimp 当前营销自动化流程文档说明：整个流程暂停时联系人不再向前移动；若暂停时间超过 Time delay 设置的时长，恢复后等待中的联系人会进入下一条规则或动作。

由此得到的设计判断是：停止推进与保留剩余等待是两种不同承诺。前者允许真实时间继续影响资格，适合与固定日期相关的任务；后者适合有意顺延序列，是用于比较的备选设计，并非声称 Mailchimp 提供冻结开关。恢复前应能理解哪些等待已经到期、接下来可能做什么。

## 证据边界

仅讨论营销自动化流程的整流程暂停与 Time delay，不推广到 Classic Automations、RSS、单个步骤或其他产品。进入下一步不等于立即发送邮件，下一步也可能是另一条规则。未实际暂停、恢复或发送营销内容；未验证部分时长、修改等待设置后的算法及实际执行延迟。

## 关键参考资料

- [Edit a Marketing Automation Flow](https://mailchimp.com/help/edit-customer-journey-map/)
- [Use Time Delay Rules](https://mailchimp.com/help/use-time-delay-rules/)
- [About Marketing Automation Flows](https://mailchimp.com/help/about-customer-journeys/)

以上于 2026-12-09 实际打开核查，使用当前页面标题；URL 中的 customer-journey 不当作独立旧版本。方案和工具覆盖以官方条件为准，不声称所有账号可用全部功能。

## 本期文件

- [中文审稿摘要与研究底稿](research.md)
- [英文发布稿](publish-en.md)
- [中文发布稿](publish-zh.md)
- [元数据与正文指纹](metadata.yaml)

审稿 pending，双语 draft；归档不代表人工批准或发布到 X。

