---
ns: MISC
aliases: ["_GET_DISCOVERABLE_COORDS"]
confidence: rage.tools iter2-medium
---
## _GET_DISCOVERABLE_LOCATION_ANCHOR_COORDS

```c
// 0x46672075B8E14E2E
Vector3 _GET_DISCOVERABLE_LOCATION_ANCHOR_COORDS(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD1840",
 "calls": 37,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "143ce2b60: location record (142f04fe0) -> its blip's position (+0xd0) or else the first point of its definition (+0x30); scripts measure player distance to it, feed GET_INTERIOR_AT_COORDS. Sorts between _GET_DISCOVERABLE_ATTRIBUTE and ..._ATTRIBUTE_AS_INT."
}
```
