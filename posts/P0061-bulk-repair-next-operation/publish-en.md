### 1/6

1/6 Before adding 'Retry failed', define what the next attempt should change.

A failure list describes an earlier attempt. It doesn't tell you whether to preserve completed work, apply new logic, or restore older values.

### 2/6

2/6 S3 Batch Operations can mark a job Complete when individual object operations have failed. Its status tells you the job ended; task results tell you which operations need investigation.

https://docs.aws.amazon.com/AmazonS3/latest/userguide/batch-ops-job-status.html

### 3/6

3/6 Zapier's full replay for Classic Zaps reruns successful steps too. It can use an old run's trigger data with the current published workflow. That makes the workflow version part of the repair decision.

https://help.zapier.com/hc/en-us/articles/8496241726989-Replay-Classic-Zap-runs

### 4/6

4/6 For supported Google Ads bulk edits, Undo starts a new bulk change. In Google's budget example, undoing an earlier batch restores its old baseline even after later edits. Repair must account for what should remain true now.

https://support.google.com/google-ads/answer/10591951?hl=en

### 5/6

5/6 Retrying only failed items fits a transient failure when prior successes still match the goal. Reprocessing more can fit a logic fix that changes the intended output. Neither choice removes the need to inspect repeated effects and dependent steps.

### 6/6

6/6 A repair review should show what will run, with which data and logic, what completed effects may repeat, and what current values may be replaced. Compare the outcome with that plan. Add detail where these boundaries changed; keep routine retries compact.

