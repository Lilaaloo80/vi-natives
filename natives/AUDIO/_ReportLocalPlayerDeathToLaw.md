---
ns: AUDIO
aliases: ["_REPORT_PLAYER_VEHICLE", "_REPORT_LOCAL_PLAYER_TO_LAW"]
confidence: rage.tools estimate low
---
## _REPORT_LOCAL_PLAYER_DEATH_TO_LAW

```c
// 0x5F6457FA0A39DB7F
void _REPORT_LOCAL_PLAYER_DEATH_TO_LAW();
```

## Research
```json
{
 "rva": "0x04BF80E0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: for the local player builds a report (14246a1a0 with the ped's dispatch id) and queues it on the law-report queue 140365c60, else resets timer 14a9fbdb4 and flushes reports; shared calls it when wanted before _SET_PLAYER_STATE_DEAD"
}
```
