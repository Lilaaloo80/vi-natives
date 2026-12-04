---
ns: PED
aliases: ["_ENABLE_PED_SCRIPT_FLAG", "_ENABLE_PED_AMBIENT_LOOK_AT"]
confidence: rage.tools estimate low
---
## _DONT_BLOCK_PED_AMBIENT_LOOK_AT

```c
// 0xED711D804A7D349C
void _DONT_BLOCK_PED_AMBIENT_LOOK_AT(Ped p0, BOOL toggle);
```

## Parameters
* **p0**:
* **toggle**:

## Research
```json
{
 "rva": "0x044BDD00",
 "calls": 12,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: true clears, false sets bit 0x20 of ped comp +0x1558; scripts pass 0 after TASK_CLEAR_LOOK_AT and 1 when the scene ends. Renamed for order: must sort DoesTextureDictExist<x<EmitFishingEvent; Enable.. sorted after the Emit block."
}
```
