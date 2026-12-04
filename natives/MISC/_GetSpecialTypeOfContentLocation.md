---
ns: MISC
aliases: ["_GET_TYPE_OF_LOCATION_BLIP", "_GET_STORE_LOCATION_CATEGORY"]
confidence: rage.tools estimate low
---
## _GET_SPECIAL_TYPE_OF_CONTENT_LOCATION

```c
// 0xF3D1E646C85D1103
int _GET_SPECIAL_TYPE_OF_CONTENT_LOCATION(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD3380",
 "calls": 14,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: content-location lookup (142f04fe0) -> type definition (+8) -> sub-def +0x10 -> enum +0x34, 0 if absent. _ROBBERY_SET_LOCATION_STATE needs value 3; scripts switch 1/3 and read 0x9F42 flags for 1. Must sort before 0x9F42; noun guessed."
}
```
