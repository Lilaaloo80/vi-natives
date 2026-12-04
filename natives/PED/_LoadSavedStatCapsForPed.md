---
ns: PED
aliases: ["_LOCK_PED_STAT", "_LOAD_PED_DEFAULT_PROPS"]
confidence: rage.tools estimate low
---
## _LOAD_SAVED_STAT_CAPS_FOR_PED

```c
// 0x75136DAA2702537E
void _LOAD_SAVED_STAT_CAPS_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD2670",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: if the ped's 0x948-byte char record (table 0x1478aba10) has enable byte +0x8e0, copies its six 0x18-stride slots at +0x850 (read by _GET_STAT_CAP_FOR_PED, cleared by 0xEB0E902B) into the ped health comp +0x188.. stride 0x18."
}
```
