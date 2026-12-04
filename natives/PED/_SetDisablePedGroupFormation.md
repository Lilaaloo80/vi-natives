---
ns: PED
aliases: ["_SET_DO_PED_KEEP_GROUP_FORMATION"]
confidence: rage.tools estimate low
---
## _SET_DISABLE_PED_GROUP_FORMATION

```c
// 0xD5EB02416EA6AA82
void _SET_DISABLE_PED_GROUP_FORMATION(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD6660",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: sets bit0 of +0x10 in the ped's group-member component (slot 0x23); _SET_DISABLE_PED_GROUP_FOLLOW writes bit1 of the same word; sniffer-dog script sets 1 right after SET_PED_AS_GROUP_LEADER/MEMBER; sorts after ..._FOLLOW"
}
```
