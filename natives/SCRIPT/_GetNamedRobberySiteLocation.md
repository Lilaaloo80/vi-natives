---
ns: SCRIPT
aliases: ["_GET_NAMED_ROBBERY_SITE_LOOT_INFO"]
confidence: rage.tools estimate low
---
## _GET_NAMED_ROBBERY_SITE_LOCATION

```c
// 0xCE1480EC0FB9D9B8
BOOL _GET_NAMED_ROBBERY_SITE_LOCATION(Hash p0, Hash p1, Hash p2, BOOL p3, Any* p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Return value

## Research
```json
{
 "rva": "0x04469150",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "LOW: optional site lookup in map 14ab76ba8 picks parent depth/offset, finds record 142e045e0(location), adds offset 142e04530(attribute) and writes id, x/y, two bytes. story000 feeds discoverable-location hashes. Sorts after _GET_NAMED_ROBBERY_SITE_INFO."
}
```
