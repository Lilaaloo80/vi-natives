---
ns: ENTITY
confidence: rage.tools exe-ghidra-medium
---
## _SET_ENTITY_THREAT_TIER

```c
// 0x734164F8B4BC9453
void _SET_ENTITY_THREAT_TIER(Entity p0, int tier, BOOL secondary);
```

## Parameters
* **p0**:
* **tier**:
* **secondary**:

## Research
```json
{
 "rva": "0x03C14E30",
 "calls": 196,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Entity types 2..4: tier<4 mapped through a table, written to +0x80 (or +0x84 when BOOL) of targeting component 0x3B. Scripts pass 0..2 on hostile peds beside SET_ENTITY_IS_TARGET_PRIORITY; the third-party dump names it THREAT_TIER."
}
```
