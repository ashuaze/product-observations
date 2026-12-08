### 1/5

1/5 A focus block has two boundaries: the time you're protecting, and which invitations the rule can act on. Google Calendar makes that second choice explicit. It changes whether existing plans are included in automatic declines.

### 2/5

2/5 On eligible Workspace accounts, focus time can auto-decline conflicting meetings. Google documents 'new and existing meetings' as the default, with 'only new meeting invitations' as an alternative.

https://support.google.com/calendar/answer/11190973?hl=en&co=GENIE.Platform%3DDesktop

### 3/5

3/5 Google defines 'new' in its API as conflicting invitations arriving while the focus event is present in the calendar. That is an arrival condition, separate from whether the meeting overlaps the focus block.

https://developers.google.com/workspace/calendar/api/v3/reference/events?hl=en

### 4/5

4/5 'New only' fits protecting future availability while keeping existing plans. Including existing meetings fits reclaiming a conflicted block, but may change commitments others rely on. Neither is the right default for every task.

### 5/5

5/5 When designing scheduled automation, show both when its targets occur and which arrivals it will handle. Make effects on existing items clear before saving. If the task is only to show availability, an automatic response may be unnecessary.

