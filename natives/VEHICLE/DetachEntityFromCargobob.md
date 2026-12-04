---
ns: VEHICLE
confidence: rage.tools exe-ghidra-medium-official
---
## DETACH_ENTITY_FROM_CARGOBOB

```c
// 0x91753F641F5D1848
void DETACH_ENTITY_FROM_CARGOBOB(Vehicle cargobob, Entity p1);
```

## Parameters
* **cargobob**:
* **p1**:

## Research
```json
{
 "rva": "0x04A80620",
 "calls": 8,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Resolves a vehicle and an entity; only if the entity's attach parent is that vehicle, releases the vehicle's pick-up rope gadget (142096c20, rope attachments) and flags each hooked entry to detach; scripts call it after _IS_ENTITY_ATTACHED_TO_VEHICLE and with rope length natives."
}
```
