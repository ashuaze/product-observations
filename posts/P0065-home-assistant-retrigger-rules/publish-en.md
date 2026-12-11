### 1/5

1/5 The back door opens at 8:00, closes, then opens again at 8:04. At 8:05 it’s open. Should a five-minute reminder fire? Checking that the door is open tells you its state now. It can’t tell you how long it’s been open.

### 2/5

2/5 Home Assistant’s state trigger lets you set “For at least” to five minutes. The countdown starts over when the door reopens. If it stays open after 8:04, the rule can fire at 8:09.
https://www.home-assistant.io/triggers/state/

### 3/5

3/5 Now try “open, wait five minutes, check the door.” In Queued mode, the first run can send a reminder at 8:05. In Restart mode, a second opening that meets the rule’s conditions replaces the first run and starts a fresh wait.
https://www.home-assistant.io/docs/automation/modes/

### 4/5

4/5 Keep the queue when each event creates work of its own, like two button presses requesting two commands from a device that handles one at a time. The queue has a limit. A burst can leave some presses unhandled.

### 5/5

5/5 Before choosing a mode, run through two events that arrive before the first action is due. Should the second reset a clock, replace the old work, or add another job? Show that consequence in the rule preview.
