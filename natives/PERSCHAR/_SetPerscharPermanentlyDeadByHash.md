---
ns: PERSCHAR
aliases: ["_SET_PERSCHAR_PED_NO_LONGER_NEEDED", "_SET_PERSCHAR_PENDING_RESPAWN_BY_HASH"]
confidence: rage.tools iter2-medium
---
## _SET_PERSCHAR_PERMANENTLY_DEAD_BY_HASH

```c
// 0x4B39FA852F2923A8
void _SET_PERSCHAR_PERMANENTLY_DEAD_BY_HASH(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BDAE90",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Hash-keyed twin of 0xA21A: perschar by hash -> +0x158 state +0x12 = 1 unconditionally (blocks respawn check 1458064f0), plus +0x13 and respawn timer as _SET_PERSCHAR_DEAD. ByHash sorts before plain twin; Outfit < x < Position."
}
```
