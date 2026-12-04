---
ns: MISC
aliases: ["_TRY_GET_POI_ENTRANCES", "_TRY_GET_LOCATION_ENTRANCES"]
confidence: rage.tools iter2-medium
---
## _TRY_GET_LOCATION_ENTRIES

```c
// 0xB4050785364D865A
Entity _TRY_GET_LOCATION_ENTRIES(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E92BA0",
 "calls": 12,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "Returns a 2-cell script array (0x20-byte elements) from entry map 0x1498F8120 that _TRY_GET_LOCATION_ENTRY_COUNT counts, and sets found; scripts iterate it after reading Destination. Sorts _COORDS < x < _ENTRY_COUNT."
}
```
