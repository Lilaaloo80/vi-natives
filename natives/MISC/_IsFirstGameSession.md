---
ns: MISC
aliases: ["_IS_FIRE_SPREAD_ENABLED"]
confidence: rage.tools estimate low
---
## _IS_FIRST_GAME_SESSION

```c
// 0x16EB5DC7B31C08F6
BOOL _IS_FIRST_GAME_SESSION();
```

## Return value

## Research
```json
{
 "rva": "0x03C0EB60",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: () -> !byte 0x1492c7428; only writer is an init callback (registered as 0x1A0475FB, switches on init mode 1/8) that sets it to 1. One telemetry call after _TELEMETRY_SET_GAME_MODE. Sorts _IS_FIRE_IN_SCRIPT_AREA.._IS_FRAGMENT_BONE_BROKEN"
}
```
