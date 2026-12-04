---
ns: MISC
aliases: ["_GET_ENTRIES_OF_LOCATION", "_GET_FIXED_LOCATION_SLOT_ENTRIES"]
confidence: rage.tools r1-medium
---
## _GET_ELEMENT_ENTRY_HASHES_OF_LOCATION

```c
// 0xE903678CC2989C3D
Any _GET_ELEMENT_ENTRY_HASHES_OF_LOCATION(Any p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD1D20",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Packed {location, element} cell -> 0x40-byte element (+0x90 default or +0x50[i], the list _GET_ELEMENT_ENTITY_OF_LOCATION reads) -> script array of each 0x28-byte entry's +0x20 hash. ENTRIES sorted after GetEnclosing; new name sorts ElementEntity<x<Enclosing."
}
```
