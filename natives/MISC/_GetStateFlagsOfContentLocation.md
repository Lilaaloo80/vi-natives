---
ns: MISC
aliases: ["_GET_UI_BLIP_STYLE_FOR_LOCATION", "_GET_STORE_LOCATION_STATUS"]
confidence: rage.tools iter2-medium
---
## _GET_STATE_FLAGS_OF_CONTENT_LOCATION

```c
// 0x9F423A432B425A7F
int _GET_STATE_FLAGS_OF_CONTENT_LOCATION(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD33E0",
 "calls": 39,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Content-location record: returns state word +0x10 (bitset read by _IS_STATE_FLAG_OF_CONTENT_LOCATION_SET) ORed with each parent's +0x68 flags; front bar/barber scripts test 0x1000/0x2000/0x20000. Mask twin of IS/SET_STATE_FLAG_OF_CONTENT_LOCATION."
}
```
