### 1/5

1/5 修改自动化流程后，再重跑昨天的记录，执行的是哪一版逻辑？Zapier 与 GitHub Actions 给出了不同约定。评审重试时，除了选中哪些失败项，还要说明本次会采用的版本。

### 2/5

2/5 在支持整次重放的付费方案中，Zapier Classic Zaps 可用旧触发数据运行当前已发布流程，也会重跑先前成功的步骤。这会生成新的运行记录，可用于把修正后的逻辑应用到旧事件。

https://help.zapier.com/hc/en-us/articles/8496241726989-Replay-Classic-Zap-runs

### 3/5

3/5 GitHub Actions 重跑沿用原事件的提交 SHA 和 git ref；重跑失败或指定作业时，也会重跑依赖它们的作业。“跑哪些”和“用哪版”需要分别说明。

https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs

### 4/5

4/5 固定事件提交也没有冻结全部环境。GitHub 文档说明，Action 标签可以移动。原始提交与各项依赖的版本，需要分别核查，不能仅凭同一个提交号承诺结果完全一致。

### 5/5

5/5 先按任务选择：重新检查原始修订，还是用修复后的逻辑处理旧事件？再让用户看清输入、版本和将再次执行的步骤。批量重放前，可以先测试读者能否准确预测这三项。

