# P68 研究底稿

核查日期 2026-12-14（北京时间）。从 2026-10-09 对应 P02 起按自然日计为 P68 / P0068。本篇综合 P62–P68 的自动化边界研究。

## 中文审稿摘要

- 用一条待发回访验收三个决定。启用时哪些人进入流程，执行前用什么数据判断，关停会如何处理已经等待的动作。
- Google Calendar 的专注时间支持只拒绝新邀请或包括已有会议。Shopify Flow 会在 Wait 到期时刷新相关店铺数据。这两种能力分别处理入选范围和执行所用的数据。
- 关停没有统一语义。Power Automate 关闭云流程后保留已有待处理运行，Shopify Flow 停用流程会停止仍在 Wait 的运行。例行维护与阻止错误发送应有不同预期。
- 推演固定同一条回访并逐项改变条件。产品行为来自官方文档，验收方法与改善效果仍待检验。

## 中文研究底稿

**研究问题。** 配置者早上开通自动追访，一条提醒排到中午。客户可能在等待期间回复，运营同事也可能提前关闭规则。对于同一条消息，产品要让人预判是否进入、是否仍有资格，以及关停是否会阻止发送。维持已有工作、取消待发工作、以及暂停后重新核查资格，都是有用但不同的选择。

**证据积累。** 通过 GitHub 插件读取 main HEAD `8164c5afd226ded92ba4b4c0ae7127ce92b3cdd7`、README、ARCHIVE、MANIFEST、两份检查脚本与 P62–P67 的六篇原始底稿和元数据。检出树和插件所读根文件与脚本的 Git blob 一致，树上尚无 P0068。下面区分各案例实际覆盖的条件，功能来源均于本次重新打开并核对相关段落。

| 原研究 | 当日核查的事实 | 对这条回访要验收的问题 |
|---|---|---|
| [P62 · Google Calendar](../P0062-calendar-focus-invitation-scope/research.md) | 符合资格的工作或学校账号可启用 Focus time 自动拒绝，范围可选仅新邀请、或同时含已有会议。[1] | 开启前已经符合条件的记录是否纳入？需要保留已有安排时，选择窄范围。 |
| [P63 · Mailchimp](../P0063-mailchimp-pause-delay-clock/research.md) | 整体暂停时联系人停止推进。按文档给出的充分条件，暂停超过设置的整个 Time delay 时长，恢复后等待者会进入下一个步骤。[2] | 暂停是否延后到期？恢复后应继续判断内容是否适用；进入下一步不保证立即送达。 |
| [P64 · Power Automate 与 Zapier](../P0064-automation-off-waiting-work/research.md) | 关闭 Power Automate 云流程后，新运行不再启动，已有待处理或进行中的运行继续；有单独取消运行的操作。[3][4] 若 Classic Zap 到计划时仍关闭，相关 Delay 后的动作不会仅因重新开启而执行。[5] | 关停影响新入口、等待中的工作，还是两者？重新打开后应明确漏发或需人工处理的项目。 |
| [P65 · Home Assistant](../P0065-home-assistant-retrigger-rules/research.md) | Restart 会在下一次满足条件的触发到来时结束旧运行，Queued 则让已有运行先走完；队列容量有限。[6] | 另一事件进来时是否替换原计划？一次新的请求可能是更新旧计划，也可能应独立处理。 |
| [P66 · Shopify Flow](../P0066-shopify-flow-wait-data-refresh/research.md) | Wait 到期时刷新相关店铺数据；停用工作流会停止仍在等待的运行，记录标为取消。[7] | 到期时读哪个版本的数据？等候期间发生的修正应否改变决定？ |
| [P67 · Airtable](../P0067-airtable-review-handoff/research.md) | 条件触发器可以在手工逐项编辑期间启动，文档建议由填表人在完成后勾选 Ready；指定表单的提交也可触发规则。[8][9] | 哪个事件确实表示业务交接？部分字段齐备和完成提交适合不同的触发承诺。 |

**本次新增对照。** P64 比较 Power Automate 和 Classic Zaps 的关停。P66 聚焦等待后的数据刷新。本篇把 Shopify Flow 同一份 Wait 文档中的刷新与停用规则一起纳入，并和 Power Automate 对照。举例，固定一条仍在等待的回访并在中午前关停。若是例行维护而已接纳的工作仍有效，继续处理可以维持承诺，但无法阻止已排定的错误动作。若发现发送模板有错，取消等待中的工作更符合任务，但也可能留下需要补处理的有效回访。比较仅覆盖文档明示的待处理云流程与 Shopify Wait，不能推出固定的取消时延、已投递消息可撤回或失败可补偿。

**反例与竞争解释。** 有些任务就是重放当时的事实。若要记录为什么一条回访入队，保留当时的触发和数据才有证据；若要决定现在还需不需要发送，应重新检查相关业务条件。刷新读不到未同步的回复，也无法防止读取后、发送前发生变化。若真正原因是客户回信根本未进系统，增加文案也不会解决实际错发。单次立即发生且没有等待、并发或外部副作用的规则，可以用更简单的确认和记录。

**可检验判断。** 先做无变更的对照，再分别加入三种事件。甲在启用前已具资格，乙在等待期间回复，丙在发送前关停。每次只改变一个条件，并让未参与配置的人写下各项会发送、跳过还是等待以及原因。对照测试投递、运行状态和入选记录。若预测一致但结果持续偏离，先查规则实现或数据来源；若结果符合约定但解释困难，检查产品在对应控制点是否说明了影响范围。用预测准确率、误发、漏发和需要人工补办的次数验证，本次未执行测试。

**范围与未解决问题。** 回访是同一动作的假设推演，不是声称这些产品内置同一种客户回信校验，也未调度或发送真实内容。官方帮助支持功能与边界，不支持用户效果、商业动机或统一最佳默认。对来源提及的具体账号、产品形态和状态保留限定，未核查其他地区或账号组合。没有运营指标。

## 核查来源

均于 2026-12-14 打开相关正文，原各期核查日期保持在各自底稿中。

1. [Google Calendar Help · Use focus time](https://support.google.com/calendar/answer/11190973?hl=en&co=GENIE.Platform%3DDesktop)。适用账号与自动拒绝范围，支持第 2 帖。
2. [Mailchimp · Edit a Marketing Automation Flow](https://mailchimp.com/help/edit-customer-journey-map/)。整体暂停后继续的条件。
3. [Microsoft Learn · Limits of automated, scheduled, and instant flows](https://learn.microsoft.com/en-us/power-automate/limits-and-config)。云流程关闭后的已有运行，支持第 4 帖。
4. [Microsoft Learn · Cancel or resubmit flow runs in bulk](https://learn.microsoft.com/en-us/power-automate/how-tos-bulk-resubmit)。独立取消、运行状态和完成核验。
5. [Zapier · Add delays to Classic Zaps](https://help.zapier.com/hc/en-us/articles/8496288754829-Add-delays-to-Classic-Zaps)。Classic Zap 关闭期间到期和重新开启的限制。
6. [Home Assistant · Automation modes](https://www.home-assistant.io/docs/automation/modes/)。Restart、Queued 的行为及容量。
7. [Shopify Help Center · Wait](https://help.shopify.com/en/manual/shopify-flow/reference/actions/wait)。等待结束刷新和停用时仍等待运行的取消，支持第 3–4 帖。
8. [Airtable · When record matches conditions](https://support.airtable.com/articles/7369519794-airtable-automation-trigger-when-record-matches-conditions)。逐项编辑、进入匹配状态与 Ready 建议。
9. [Airtable · When a form is submitted](https://support.airtable.com/articles/4764749250-airtable-automation-trigger-when-a-form-is-submitted)。指定表单提交可启动后续动作。

## 发稿前检查

- 保持回访目标和动作一致，按入选、复查、关停各做一次可反驳的预测。以维护与阻止错发的反例校验停止策略，以历史证据反例收窄刷新建议。
- 正文区分官方规则和作者建议，没有冒充产品实测、账号数据或因果效果。
- 仓库随附官方 twitter-text 3.1.0 核验序号、链接、Unicode 及换行。英文加权长度 227 / 246 / 257 / 252 / 252，中文 166 / 163 / 183 / 186 / 160，均不超过 280。
- 数量和正文指纹由检查器 split_posts 与 body_hash 生成。双语稿均待人工审核。
