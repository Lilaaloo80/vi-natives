---
ns: ENTITY
aliases: ["_CLEAR_ENTITY_BLOCKED_CARRY_SLOTS", "_CLEAR_CARRY_SLOTS_OF_ENTITY"]
confidence: rage.tools iter2-medium
---
## _CLEAR_CARRIABLE_ENTITY_SOCKETS

```c
// 0xB5E624F346D66A30
void _CLEAR_CARRIABLE_ENTITY_SOCKETS(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C06000",
 "calls": 17,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(entity): zeroes all three socket-hash slots +0x948/+0x960/+0x978 of the carry component that _BIND_CARRIABLE_ENTITY_TO_SOCKET fills; scripts call it on a tagged item before re-binding to human_duffle_back. Window CanPedCarry..ClearCompound"
}
```
