---
ns: PAD
confidence: rage.tools iter1-medium
---
## _IS_MOTION_TRIGGER_SETTING_ENABLED

```c
// 0xA0CB60782A68AC03
BOOL _IS_MOTION_TRIGGER_SETTING_ENABLED();
```

## Return value

## Research
```json
{
 "rva": "0x04BCFA10",
 "calls": 190,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0x04BCFA10->FUN_1436e89e0 returns byte +0x2a4 of profile/control settings (DAT_14aad3ce0 vfunc +0x48, where IS_LOOK_INVERTED reads +0x208); 190 minigame/prompt calls (beachinfluencer, bankheistprepstealsafe, 0x0FD9B621). Not IS_MOUSE_LOOK_INVERTED."
}
```
