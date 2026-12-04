---
ns: PED
confidence: rage.tools estimate low
---
## _IS_PED_HIDING

```c
// 0xD90C8057DCE6B7D1
BOOL _IS_PED_HIDING(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD0990",
 "calls": 29,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: ped motion comp (slot 0x2c, mood stack +0x1db0) state object +0x1db8 whose +0x18 == 0x784D94AD. Scripts skip interactions/ambush for the player when true. State unresolved; window HEADING_TOWARDS_POSITION..IS_PED_HUMAN."
}
```
