# Home Assistant 开门提醒：五分钟从哪次开门算起？

- 期号 P65 / P0065
- 日期 2026-12-11（北京时间）
- 周期 P62–P68 · 产品如何让用户理解自动化何时会行动、何时会停止？
- 读者价值：用两次触发检查规则，决定需要按连续状态计时、重启手头运行，还是保留每一笔待处理请求。

门关上又打开以后，检查现在是否开着，无法证明门已经连续开了五分钟。Home Assistant 的持续时间触发、Restart 和 Queued 分别处理状态持续、运行替换和顺序保留。规则预览可以展示第二个事件怎样改变提醒时间或待办队列。

文中时间线是对公开功能规则的推演。没有真实设备或通知投递实测。持续计时遇到系统重启或自动化重载时会重置，队列也有容量限制。

- [官方状态触发器文档](https://www.home-assistant.io/triggers/state/)
- [官方自动化模式文档](https://www.home-assistant.io/docs/automation/modes/)
- [研究底稿与核查来源](research.md) · [中文发布稿](publish-zh.md) · [英文发布稿](publish-en.md) · [元数据](metadata.yaml)
