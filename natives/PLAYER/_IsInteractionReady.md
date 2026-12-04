---
ns: PLAYER
confidence: rage.tools iter2-medium
---
## _IS_INTERACTION_READY

```c
// 0x127634E91716C1A1
BOOL _IS_INTERACTION_READY(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04502FA0",
 "calls": 30,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(interaction,bool): class-0xD5CBB7E8 interaction passes state check, +0x84==1 (and +0x78==1 if bool), user ped +0x1f0 has +0xbd8==0. Scripts gate scene start with it; sits after _IS_INTERACTION_INACTIVE, before IS_PLAYER_CONTROL_ON."
}
```
