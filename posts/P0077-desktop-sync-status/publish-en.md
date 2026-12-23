### 1/4

1/4 A sync icon should answer whether a local action reached the cloud—not merely whether the app is running. Dropbox and Google Drive expose different evidence for that decision.

### 2/4

2/4 Dropbox names the state: indexing, syncing, paused, up to date, or unable to sync. While indexing, it warns that changes won’t be reflected. That is a useful boundary, not just a spinner.
https://help.dropbox.com/sync/check-sync-status

### 3/4

3/4 Drive for desktop shows recently synced files, current activity, detailed sync history, errors and pause/resume control. It makes the process inspectable, even when the final state is not attached to one file.
https://support.google.com/drive/answer/10838124

### 4/4

4/4 For destructive actions, an app-level green light is weak evidence. Test deleting or editing during indexing and pause states. Can users tell which copy is current, and what action recovers the mismatch?
