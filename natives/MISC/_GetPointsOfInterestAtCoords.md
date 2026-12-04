---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_POINTS_OF_INTEREST_AT_COORDS

```c
// 0x70B3F63F7CD86634
Any _GET_POINTS_OF_INTEREST_AT_COORDS(Vector3 p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445E8C0",
 "calls": 9,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: (coords) -> script array of {hash, kind} from service 0x3b0650ff3314bd3f (as _GET_CURRENT_OWNED_PROPERTIES); scripts search kind 'Property' and feed hashes to _GET_PROPERTY_INFO. Window forbids GET_PROPERTIES (sorts after GET_PROP_FOR)."
}
```
