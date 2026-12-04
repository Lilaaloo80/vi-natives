---
ns: MISC
aliases: ["GET_FIRST_PED_CARRYING_ITEM", "_GET_FIXED_LOCATION_SLOT_DATA"]
confidence: rage.tools estimate low
---
## _GET_ELEMENT_ENTITY_OF_LOCATION

```c
// 0x884A4CF4F8B77332
Entity _GET_ELEMENT_ENTITY_OF_LOCATION(Any p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD1CC0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: 1/2: {location id, sub-index} (native.cs passes {p0,-1}); content location record (142f04fe0) +0x50 list of 0x40-byte elements, each resolved by 140c1a990 and turned into an entity handle; returns Entity. Sorts after _GET_DOORS_IN_GROUP."
}
```
