# P57｜Zapier 与 GitHub Actions：重试会运行哪一版？

- 稳定编号：P0057；原期号：P57
- 日期：2026-12-03（Asia/Shanghai）
- 研究主题：批量操作如何表达选择范围、部分成功与重试结果？（P55–P61，第 3 篇）
- 读者价值：让产品经理、设计师与独立开发者把重跑的输入、版本与步骤范围分别验收，区分重查原始修订与用修正逻辑处理旧事件。
- 观点总结：Zapier Classic Zaps 整次重放可将旧触发数据交给当前已发布流程；GitHub Actions 重跑保留原事件的提交 SHA 与 ref。固定事件上下文也不能独自保证全部依赖固定或结果一致。
- 证据边界：当前规则来自当日打开的官方文档；案例任务不同，不作优劣排名。任务适配与呈现建议为作者分析；无实际工作流重放、截图或用户实验。
- 状态：pending，双语 draft；归档不代表人工批准或已发布到 X。

## 稿件与研究

- [中文审稿摘要、比较与核查来源](research.md)
- [英文发布正文](publish-en.md)
- [独立编写的中文发布正文](publish-zh.md)
- [状态、时间与正文指纹](metadata.yaml)

## 关键参考

- [Zapier｜Replay Classic Zap runs](https://help.zapier.com/hc/en-us/articles/8496241726989-Replay-Classic-Zap-runs)
- [GitHub｜Re-running workflows and jobs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs)
- [GitHub｜Using pre-written building blocks in your workflow](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/find-and-customize-actions)

积累依据：[P55 选择范围](../P0055-gmail-shopify-select-all-scope/research.md)、[P56 结果与修复范围](../P0056-mailchimp-import-repair-scope/research.md)。本篇新增重试的版本及依赖边界，完整来源见研究底稿。

