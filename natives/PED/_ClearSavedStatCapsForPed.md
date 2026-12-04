---
ns: PED
aliases: ["_CLEAR_SAVED_PERSCHAR_STATE_FOR_PED"]
confidence: rage.tools estimate low
---
## _CLEAR_SAVED_STAT_CAPS_FOR_PED

```c
// 0xEB0E902B3EDC3D5C
void _CLEAR_SAVED_STAT_CAPS_FOR_PED(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BC88E0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: ped comp +0x58 char id -> 0x948-byte record of table 0x1478aba10; zeroes its six 0x18-byte slots at +0x850 and enable byte +0x8e0, the block _GET_STAT_CAP_FOR_PED reads and 0x75136DAA loads. Script resets armour zone health after it."
}
```
