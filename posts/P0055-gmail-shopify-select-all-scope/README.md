# P55｜Gmail 与 Shopify：“全选”的范围何时该跨页？

- 稳定编号：P0055；原期号：P55
- 日期：2026-12-01（Asia/Shanghai）
- 研究主题：批量操作如何表达选择范围、部分成功与重试结果？（P55–P61，第 1 篇）
- 本篇读者价值：帮助产品经理、设计师与独立开发者区分按页选择与按规则选择，并把跨页范围写进批量操作的验收条件。
- 观点总结：Gmail 电脑端与 Shopify 桌面管理后台均区分本页和更大集合；“已选数量”应结合对象单位与集合边界理解。逐页检查与整组处理各有合理任务，不存在每次都扩大范围的默认最优解。
- 证据边界：功能事实来自当日实际打开的一手文档。范围呈现与用户预测测试属于作者建议，未做账号体验或效果实验；文档未说明选择到执行间集合变化如何处理。
- 状态：pending，双语 draft；归档不代表人工批准或已发布到 X。

## 稿件与研究

- [中文审稿摘要、研究论证与来源](research.md)
- [英文发布正文](publish-en.md)
- [独立编写的中文发布正文](publish-zh.md)
- [状态、时间与正文指纹](metadata.yaml)

## 关键参考

- [Google｜Delete messages in Gmail（Computer）](https://support.google.com/mail/answer/7401?hl=en&co=GENIE.Platform%3DDesktop)
- [Shopify｜Using bulk actions in your Shopify admin（Desktop 部分）](https://help.shopify.com/en/manual/shopify-admin/productivity-tools/bulk-actions)

积累依据：[P54 综合底稿](../P0054-file-copy-task-conditions-review/research.md)。本篇延续其中提出的下一周期问题，增加跨页选择及集合变化的边界，不重复 Gmail Undo Send。

