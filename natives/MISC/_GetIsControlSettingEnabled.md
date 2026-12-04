---
ns: MISC
aliases: ["_GET_IS_LOCAL_PLAYER_STATE_FLAG", "_GET_IS_OPTION_ENABLED"]
confidence: rage.tools estimate low
---
## _GET_IS_CONTROL_SETTING_ENABLED

```c
// 0x453AE3B23F2C6BF2
BOOL _GET_IS_CONTROL_SETTING_ENABLED();
```

## Return value

## Research
```json
{
 "rva": "0x03CD2210",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: 0/1: byte +0x2b5 of the settings object (14aad3ce0+8 vfunc +0x48) beside control settings +0x280 (hold to reel) and +0x2a4 (motion trigger); billionairewheelchairescape skips SET_PED_ACCURACY(100) when set. Family _GET_IS_*_SETTING_ENABLED."
}
```
