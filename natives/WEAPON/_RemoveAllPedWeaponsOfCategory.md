---
ns: WEAPON
aliases: ["REMOVE_ALL_PED_WEAPONS"]
confidence: rage.tools exe-ghidra-medium
---
## _REMOVE_ALL_PED_WEAPONS_OF_CATEGORY

```c
// 0xB6BD7F776A5B4AEC
void _REMOVE_ALL_PED_WEAPONS_OF_CATEGORY(Ped p0, int category, Hash removeReason);
```

## Parameters
* **p0**:
* **category**:
* **removeReason**:

## Research
```json
{
 "rva": "0x04A8BE80",
 "calls": 21,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Resolves ped inventory, iterates items whose info+0x30 == int arg and removes each via the _REMOVE_PED_WEAPONS_OF_TYPE helper with reason 0x8F86DE4F; scripts pass (ped, 3, 0x8F86DE4F) after HAS_PED_GOT_WEAPON fails; 4th cell unread."
}
```
