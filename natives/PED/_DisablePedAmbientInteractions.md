---
ns: PED
aliases: ["_DISABLE_PED_AMBIENT_REACTIONS", "_DISABLE_PED_AMBIENT_SPEECH"]
confidence: rage.tools estimate low
---
## _DISABLE_PED_AMBIENT_INTERACTIONS

```c
// 0x4B82B05DFBDE3A99
void _DISABLE_PED_AMBIENT_INTERACTIONS(Entity p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044FE320",
 "calls": 1702,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: flag bits 0/1/3/4 into ped-brain comp +0x2C/+0x38/+0x4C (args 0,1,2,4,6,8,16,18,24); 0x70F2 reads them back. 1 set before REGISTER_INTERACTION_GROUP, 0 on release with SHUN_PLAYER. Prior SPEECH unsupported; DISABLE_MOVABLE.. < name < DISABLE_PLAYER"
}
```
