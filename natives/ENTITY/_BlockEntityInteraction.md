---
ns: ENTITY
aliases: ["_BLOCK_ENTITY_DESPAWN"]
confidence: rage.tools estimate low
---
## _BLOCK_ENTITY_INTERACTION

```c
// 0x6B50ABCAE5A23505
void _BLOCK_ENTITY_INTERACTION(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BC6DC0",
 "calls": 32,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: per type sets object +0x20 bit 52 / safe +0x1d, ped comp +0xE40 bit 8, adds/removes it in the relationship manager list, sets interaction comp +0x180 bit 5 and fires its change callback (5); compound workers get 1"
}
```
