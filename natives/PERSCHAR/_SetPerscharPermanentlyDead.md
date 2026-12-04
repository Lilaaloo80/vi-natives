---
ns: PERSCHAR
aliases: ["_SET_PERSCHAR_PERSIST", "_SET_PERSCHAR_PENDING_RESPAWN"]
confidence: rage.tools iter2-medium
---
## _SET_PERSCHAR_PERMANENTLY_DEAD

```c
// 0xA21A9B863500F9D0
void _SET_PERSCHAR_PERMANENTLY_DEAD(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BDAEE0",
 "calls": 25,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Perschar handle -> +0x158 state +0x12 = 1 unconditionally (the flag 0x98EC sets only when info +0x113 allows), plus +0x13 and the respawn timer. Scripts call it when the perschar ped stops being active or after 0x98EC."
}
```
