---
ns: MISC
aliases: ["_IS_PURSUIT_ACTIVE"]
confidence: rage.tools iter2-official
---
## IS_STUNT_JUMP_IN_PROGRESS

```c
// 0xDF426314DCD4B02A
BOOL IS_STUNT_JUMP_IN_PROGRESS();
```

## Return value

## Research
```json
{
 "rva": "0x03E8C5B0",
 "calls": 4,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Manager 0x1498f84c0 state +0x764>1 or a live 400-byte entry. Same manager: bool setter scripts pass !IS_PED_EXITING_TRANSPORT, reset before SET_TIME_SCALE(0.35). Getaway gates !this && !IS_ENTITY_IN_AIR. 0/1 cells; window fits."
}
```
