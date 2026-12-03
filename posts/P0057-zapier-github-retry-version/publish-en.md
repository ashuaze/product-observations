### 1/5

1/5 You edit an automation, then retry yesterday's run. Does it use yesterday's logic or today's? Zapier and GitHub Actions expose different contracts. Reviewing only 'failed steps or all steps' misses that version choice.

### 2/5

2/5 For Classic Zaps on eligible paid plans, Zapier's full replay reuses prior trigger data with the current published workflow. It also reruns successful steps. This can apply repaired logic to an old event; it's a new run.

https://help.zapier.com/hc/en-us/articles/8496241726989-Replay-Classic-Zap-runs

### 3/5

3/5 GitHub Actions reruns use the original event's commit SHA and git ref. Rerunning failed or selected jobs also reruns their dependent jobs. Scope and version are separate promises.

https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs

### 4/5

4/5 That doesn't freeze the whole environment. GitHub notes that action tags can move. Pinning the event's commit and pinning each dependency are separate decisions. Review which dependencies are fixed before expecting identical results.

### 5/5

5/5 Choose the retry contract from the task: recheck the original revision, or apply repaired logic to an old event. Then expose the input, version and steps that will run again. Before confirming a bulk replay, test whether users can predict all three.

