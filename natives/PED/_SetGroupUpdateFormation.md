---
ns: PED
confidence: rage.tools iter1-medium
---
## _SET_GROUP_UPDATE_FORMATION

```c
// 0x851C5AEB9521BC54
void _SET_GROUP_UPDATE_FORMATION(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD7100",
 "calls": 48,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04BD7100->FUN_144be2e00 resolves ped group (SharedBy19_RemoveGroup) and if state +0x1260 is 6 or 7 sets bit 0x10 of +0x12e9; 48 calls right after CREATE_GROUP/_CREATE_PED_GROUP_WITH_FORMATION + member setup (alleyambush, atmrobbery). Not SET_HEALTH_SNACKS_*."
}
```
