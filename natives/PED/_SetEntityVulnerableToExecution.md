---
ns: PED
aliases: ["_SET_FORCE_PED_DAMAGE_FLAG"]
confidence: rage.tools estimate low
---
## _SET_ENTITY_VULNERABLE_TO_EXECUTION

```c
// 0x08ADEC6B6C8DF312
void _SET_ENTITY_VULNERABLE_TO_EXECUTION(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD6CF0",
 "calls": 19,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: writes byte +0x41 of the ped damage-modifier record (created when TRUE, looked up when FALSE); scripts set 1 near _REACTIVATE_PED_HEADSHOT_EXECUTE_SLOWCAM and on peds left at 99 health; sorts before _SET_FACTION_ENABLED"
}
```
