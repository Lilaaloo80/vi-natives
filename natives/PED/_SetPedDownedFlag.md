---
ns: PED
aliases: ["_SET_PED_INCAPACITATION_FLAGS"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_PED_DOWNED_FLAG

```c
// 0x307E45B8298490C4
void _SET_PED_DOWNED_FLAG(Ped p0, int flag, BOOL toggle);
```

## Parameters
* **p0**:
* **flag**:
* **toggle**:

## Research
```json
{
 "rva": "0x04BD8B40",
 "calls": 87,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "(ped,mask,bool): FUN_144be13d0 sets or clears the mask in the config word +0x218 of incapacitation component 0x15, creating it only when the default (from ped info) differs; scripts set masks 0x20000/0x8000/0x4000 beside SET_PED_CAN_BE_INCAPACITATED and DISABLE_PED_INJURED_ON_GROUND_BEHAVIOUR. [RDR2 same native: _SET_P"
}
```
