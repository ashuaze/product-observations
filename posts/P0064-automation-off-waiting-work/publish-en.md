### 1/5

1/5 An automated follow-up is waiting. You switch the workflow off. Will it still send?

Power Automate and Zapier Classic Zaps show why "off" needs a second explanation: what happens to work already waiting.

### 2/5

2/5 Power Automate: turning a cloud flow off stops new runs. In-progress and pending runs continue.

That can preserve accepted work during maintenance. It is insufficient if those runs are the problem.
https://learn.microsoft.com/en-us/power-automate/limits-and-config

### 3/5

3/5 Zapier Classic Zaps: if a Delay is due to resume while the Zap is off, later actions will not run just because you turn it back on.

For a paused follow-up, "back on" does not mean "catch up."
https://help.zapier.com/hc/en-us/articles/8496288754829-Add-delays-to-Classic-Zaps

### 4/5

4/5 Letting accepted work finish can preserve valid follow-ups and allow bad ones through. Skipping actions due while off can prevent those sends and leave valid work undone.

Choose based on what must survive the stop.

### 5/5

5/5 When designing automation with waiting work, explain new-run control and waiting-work control separately: what can still execute, and what will not resume automatically.

Test it: can users predict one waiting follow-up while off and after restart?

