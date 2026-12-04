---
ns: STATS
aliases: ["_STAT_OBJECTIVE_FINAL_STEP", "_STAT_RECORD_OBJECTIVE_STEP"]
confidence: rage.tools estimate low
---
## _STAT_OBJECTIVE_SUCCEEDED

```c
// 0xB3482A05B38622A2
void _STAT_OBJECTIVE_SUCCEEDED(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044643D0",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: same id mapping, posts one-int event via 143330470; syntheticslab calls it when the last step is reached, gamemodes after setting content location state 7; sorts after _STAT_OBJECTIVE_PROGRESS."
}
```
