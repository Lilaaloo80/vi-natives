---
ns: ENTITY
aliases: ["_IS_ANY_SPEECH_QUEUED_FOR_ENTITY", "_IS_DYNAMIC_ENTITY_FLAG_SET"]
confidence: rage.tools estimate low
---
## _IS_ATTACHED_TO_ARTICULATED_VEHICLE

```c
// 0x473BB18D1D7C82E9
BOOL _IS_ATTACHED_TO_ARTICULATED_VEHICLE(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0D710",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: physics component (+0x9c) linked entity at +0x120, TRUE if its archetype +0x413 bit 0x20 (the articulated-part flag _SET_GENERIC_PART_RATIO tests); prop in tagged vehicle after _HAS_ATTACHED_OBJECTS_LATCHED; sorts IsAnyEntity..IsContext"
}
```
