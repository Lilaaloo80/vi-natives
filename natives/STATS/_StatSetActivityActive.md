---
ns: STATS
aliases: ["_STAT_WATCHING_MEDIA"]
confidence: rage.tools estimate low
---
## _STAT_SET_ACTIVITY_ACTIVE

```c
// 0x9B59BE8D75811EA2
void _STAT_SET_ACTIVITY_ACTIVE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044647F0",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: posts a one-byte stats message (143330040, queue 0x148568a78); worldevents shops script (modshop/paynspray vehicle sessions) passes 1 when the session starts and 0 on cleanup; noun a guess, sorts StatRecord*..StatSetCheat"
}
```
