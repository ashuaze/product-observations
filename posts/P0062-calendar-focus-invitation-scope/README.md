# P62｜Google Calendar 专注时间：保护未来，还是改动已有安排？

- 稳定编号：P0062；原期号：P62
- 日期：2026-12-08（Asia/Shanghai）
- 研究主题：产品如何让用户理解自动化何时会行动、何时会停止？（P0062–P0068）
- 内容类型：完整分析；英文与中文各 5 条
- 读者价值：区分目标会议的发生时间与邀请进入规则的时点，按任务决定是否让自动化影响已有安排。

## 观点总结

Google Calendar 的 Focus time 可选择只拒绝新会议邀请，或包含已有冲突会议。前者适合在保留已有计划的前提下保护后续安排，后者适合有意重新留出被占用的时段；两者都有成本。API 对新邀请的定义还涉及专注事件在日历中存在期间的到达条件，并不只是会议落在哪个时段。

本篇建议：设置定时自动化时，分别说明目标发生在何时、哪些到达项目被处理，以及已有项目是否受影响。仅需表达忙碌时，可以不启用自动拒绝。

## 证据边界

以当日 Google Calendar 电脑端帮助和 Calendar API v3 文档为功能依据，限定符合条件的 Workspace 账号与主日历上的 Focus time。不是所有个人账号均可用，不把会议拒绝等同于替组织者取消会议，也不承诺任何编辑、删除或关停会恢复过去的回复。

没有账号实操、界面审计或行为实验。选择的收益与代价、呈现建议均为本账号分析；不把团队希望保护专注时间的公开目标写成已实现的效果。

## 关键参考资料

- [Google Calendar：Use focus time](https://support.google.com/calendar/answer/11190973?hl=en&co=GENIE.Platform%3DDesktop)
- [Calendar API v3：Events](https://developers.google.com/workspace/calendar/api/v3/reference/events?hl=en)
- [Calendar API：Manage status events](https://developers.google.com/workspace/calendar/api/guides/calendar-status)
- [2021 年团队发布文章](https://workspaceupdates.googleblog.com/2021/10/set-aside-time-for-focus-in-google.html)，仅作历史目标对照，不用旧方案列表替代当前条件。

均于 2026-12-08 实际打开核查，具体证据与未知项见底稿。

## 本期文件

- [中文审稿摘要与研究底稿](research.md)
- [英文发布稿](publish-en.md)
- [中文发布稿](publish-zh.md)
- [元数据与正文指纹](metadata.yaml)

审稿 pending，双语 draft；归档不等同于人工批准或 X 发布。

