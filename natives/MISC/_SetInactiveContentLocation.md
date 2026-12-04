---
ns: MISC
aliases: ["_SET_LOCATION_TERTIARY_FLAG"]
confidence: rage.tools estimate low
---
## _SET_INACTIVE_CONTENT_LOCATION

```c
// 0x87417DE2610632F0
void _SET_INACTIVE_CONTENT_LOCATION(Hash p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD7690",
 "calls": 124,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: as _SET_HIDDEN_CONTENT_LOCATION but bit 3 of the content-location bitset (141622710(entry,3,b,2)); billionaireconfront toggles a dozen ammunation location hashes together. Bit-3 meaning guessed; sorts _SET_HOURS_ < x < _SET_LENS_."
}
```
