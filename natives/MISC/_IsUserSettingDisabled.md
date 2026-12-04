---
ns: MISC
confidence: rage.tools estimate low
---
## _IS_USER_SETTING_DISABLED

```c
// 0xFC1AC7DA6AC6BC36
BOOL _IS_USER_SETTING_DISABLED();
```

## Return value

## Research
```json
{
 "rva": "0x044C0BB0",
 "calls": 6,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns NOT byte +0x377 of the same profile settings object (0x14aad3ce0 vfunc +0x48); shared hint/notification code changes its 6000 ms display path on it. Which option is unknown; window _IS_UI_MESSAGE.. < x < _IS_VEHICLE_AI.."
}
```
