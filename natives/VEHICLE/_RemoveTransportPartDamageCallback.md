---
ns: VEHICLE
aliases: ["_REMOVE_VEHICLE_ACTIVE_EFFECT", "_REMOVE_TRANSPORT_EXTENSION"]
confidence: rage.tools estimate low
---
## _REMOVE_TRANSPORT_PART_DAMAGE_CALLBACK

```c
// 0xF5297C699B69D355
void _REMOVE_TRANSPORT_PART_DAMAGE_CALLBACK(Vehicle p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A8D0B0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: removes the type-4 key-0 record from vehicle comp list +0x3bc/+0x3c0, exactly the record _ADD_PART_DAMAGE_CALLBACK_TO_VEHICLE adds (disasm: type 4); window forbids RemovePart..; called after SET_TRANSPORT_CONFIG_FLAG 50/51."
}
```
