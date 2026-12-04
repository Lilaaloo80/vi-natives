---
ns: LAW
confidence: rage.tools exe-ghidra-medium
---
## _CLEAR_PED_LAW_RECORDS_FOR_FACTION

```c
// 0xA69A47FF7FACE4E7
void _CLEAR_PED_LAW_RECORDS_FOR_FACTION(Ped p0, Hash faction, int p2, BOOL p3);
```

## Parameters
* **p0**:
* **faction**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x03C06570",
 "calls": 57,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "ped law component (140d01e10) -> faction slot (141ba2a00) -> destroys its list of 0x180-byte records and zeroes count; scripts call it with Hash(\"law\") beside CLEAR_PLAYER_WANTED_LEVEL and _ABSOLVE_PED_FROM_WITNESSES"
}
```
