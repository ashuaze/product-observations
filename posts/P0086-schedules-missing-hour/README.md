# P86｜每天 2:30 的报表，遇到少一小时怎么办？

- 日期为 2027-01-01（北京时间）。稳定编号 P0086。
- 研究主题为 P83–P89「产品如何让重复安排应对例外？」。
- 读者可以据此区分按当地钟点交付与按固定间隔运行，并在验收中覆盖钟点被跳过或重复的日期。

AWS EventBridge Scheduler 的当地时间 cron 会跳过不存在的钟点，按天的间隔排程以 24 小时计算。洛杉矶例子说明，维持间隔仍可能错过当地交接。改用临时运行时刻、接受漏跑和如何展示例外是本期的设计分析。云端产品行为依据公开文档，另在本地计算了时区转换。

参考 [AWS 排程文档](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)、[NIST 夏令时规则](https://www.nist.gov/pml/time-and-frequency-division/popular-links/daylight-saving-time-dst) 和 [Google Cloud Scheduler 时区指南](https://docs.cloud.google.com/scheduler/docs/configuring/cron-job-schedules)。

[研究底稿与核查](research.md) · [英文发布稿](publish-en.md) · [中文发布稿](publish-zh.md) · [元数据](metadata.yaml)
