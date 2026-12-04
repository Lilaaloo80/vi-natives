---
ns: MISC
aliases: ["_CLEAR_EXTRA_LOCATION_TAGS"]
confidence: rage.tools estimate low
---
## _CLEAR_EXTRA_CONTENT_LOCATION_TAGS

```c
// 0x9BFDBBCCD9146AD2
void _CLEAR_EXTRA_CONTENT_LOCATION_TAGS(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CCE1C0",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: content-location record (table 0x149e25070) tag count +0x2c = 0, then refresh 140314900: clears the list _ADD/_REMOVE_CONTENT_LOCATION_TAG edit. EXTRA keeps exe order _CLEAR_DOOR_FLAGS_REQUEST/_CLEAR_ENABLED_* < x < _CLEAR_EXTRA_OBJECT_FLAG."
}
```
