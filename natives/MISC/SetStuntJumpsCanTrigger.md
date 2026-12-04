---
ns: MISC
aliases: ["_SET_DISPATCH_PAUSED"]
confidence: rage.tools r1-official
---
## SET_STUNT_JUMPS_CAN_TRIGGER

```c
// 0x58B086DFD377A745
void SET_STUNT_JUMPS_CAN_TRIGGER(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E82920",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Stores bool at +0x760 of manager 0x1498f84c0 whose +0x764 state IS_STUNT_JUMP_IN_PROGRESS reads (scripts gate it with vehicle IS_ENTITY_IN_AIR). Getaway passes !IS_PED_EXITING_TRANSPORT, cleanup passes 1. GTA V sig; fits ..SET_THIS_SCRIPT_CAN_BE_PAUSED."
}
```
