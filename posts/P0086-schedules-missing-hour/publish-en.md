### 1/4

1/4 A report is scheduled for 2:30 a.m. every day in Los Angeles. On March 14, 2027, the clock jumps over 2:30. AWS EventBridge Scheduler skips that run when you use a local cron schedule.
https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html

### 2/4

2/4 Switch to a 24-hour interval. If the previous run was at 2:30, the next one is scheduled for 3:30 local time. The spacing holds. If a team needs the report by 3:15 local, the job is already late before it starts.

### 3/4

3/4 A one-day fallback at 3 a.m. leaves 15 minutes before that handoff. It’s an option if the data is ready and the job can finish in time. If people can go a day without the report, skipping may be the right call.

### 4/4

4/4 When people set up a local schedule, show the next clock-change day. Will the job start at a different time, run once during a repeated hour, or skip? Test whether users can tell when they’ll need another way to get the report.
