### 1/5

1/5 Amazon S3 Batch Operations applies one action to a list of stored objects. Its Complete status doesn't guarantee every object's operation succeeded. For bulk-action UX, finishing the job and verifying the results need separate evidence.

https://docs.aws.amazon.com/AmazonS3/latest/userguide/batch-ops-job-status.html

### 2/5

2/5 AWS also says tasks needn't run in the input list's order. If a job stops partway through, the first half of the list isn't a reliable record of what succeeded. A progress percentage cannot identify the next repair set.

### 3/5

3/5 At job creation, you can request a report covering all tasks or only failed ones. Report generation after completion, failure or cancellation requires at least one task to have been successfully invoked. Plan the evidence before execution.

https://docs.aws.amazon.com/AmazonS3/latest/userguide/batch-ops-examples-reports.html

### 4/5

4/5 Failure-only reports can suit targeted repair. All-task reports can also show recorded successes, which matters when deciding what to keep or reverse. Choose coverage from the next decision; more detail adds volume without always adding value.

### 5/5

5/5 Review a batch UI with two questions: has execution ended, and which items need attention? Test it with a finished job that has failures, then a cancelled job. Users should be able to choose the next items without guessing from list position.

