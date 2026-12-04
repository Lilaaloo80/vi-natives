---
ns: PED
aliases: ["_UNBLOCK_PED_SPEECH"]
confidence: rage.tools iter2-high
---
## _UNBLOCK_PED_GETUP

```c
// 0x6D7347397E589D74
void _UNBLOCK_PED_GETUP(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BDC8C0",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "gets/creates ped sub-object +0x1F38 (FUN_141223540) and zeroes its +0x198, the timer _BLOCK_PED_GETUP_FOR_TIME sets to now+ms; escapetime calls it right before _GIVE_PED_GETUP_OVERRIDE; window UNBLOCK_PED_EVENT_TYPE..UNREGISTER"
}
```
