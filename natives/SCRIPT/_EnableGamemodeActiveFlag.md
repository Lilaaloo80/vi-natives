---
ns: SCRIPT
aliases: ["_ENABLE_SCRIPT_GLOBAL_FLAG"]
confidence: rage.tools estimate low
---
## _ENABLE_GAMEMODE_ACTIVE_FLAG

```c
// 0x6674573ADCBC327A
void _ENABLE_GAMEMODE_ACTIVE_FLAG(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0445D4B0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: stores the bool in global 0x149df7850, read by 140671d10 (gates a position/timer update) and cleared on state 7; gamemodes.cs passes 1 on init and 0 on teardown. Sorts between _ENABLE_EXCLUSIVE_JUNCTION_... and _ENABLE_JUNCTION_ENTRANCE_PRIORITY."
}
```
