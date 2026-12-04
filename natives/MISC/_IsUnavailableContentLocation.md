---
ns: MISC
aliases: ["_IS_SUPPRESSED_CONTENT_LOCATION"]
confidence: rage.tools iter2-high
---
## _IS_UNAVAILABLE_CONTENT_LOCATION

```c
// 0x29517EB3D1233D86
BOOL _IS_UNAVAILABLE_CONTENT_LOCATION(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD4B80",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "143ce0fd0 returns bit 1 of byte +0x10 of the content-location record (142f04fe0), the bit _SET_UNAVAILABLE_CONTENT_LOCATION toggles (bit 0 = _IS_DISCOVERED_CONTENT_LOCATION, bit 2 hidden). shared.cs skips locations where true. Sorts after _IS_STUCK_DOOR."
}
```
