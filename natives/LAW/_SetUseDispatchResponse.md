---
ns: LAW
aliases: ["_SET_WANTED_ACTION_DISPATCH_ALLOWED"]
confidence: rage.tools estimate low
---
## _SET_USE_DISPATCH_RESPONSE

```c
// 0x83959D5574D7F0BE
void _SET_USE_DISPATCH_RESPONSE(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E917C0",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: on a type-1 incident sets bit 35 of flags +0xb240; clubdeal calls it after SET_DISPATCH_COPS_FOR_PLAYER(id,1) and before 0x8A31; cubanintro before _SET_WANTED_ALERTED. Sorts _SET_TRANSITION_PRESET_STAGE < x < _SET_USE_RESPAWN_FLAG."
}
```
