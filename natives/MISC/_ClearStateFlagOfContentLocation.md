---
ns: MISC
aliases: ["_CLEAR_LOCATION_FLAG", "_CLEAR_SCRIPT_CONTENT_STATE"]
confidence: rage.tools iter2-high
---
## _CLEAR_STATE_FLAG_OF_CONTENT_LOCATION

```c
// 0xC663AE0D5D968A80
void _CLEAR_STATE_FLAG_OF_CONTENT_LOCATION(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CCE580",
 "calls": 394,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Same per-flag switch as _SET_STATE_FLAG_OF_CONTENT_LOCATION with value 0 (case 2: 141622710(entry,2,0,2)); scripts call it with the same (hash,11) when _IS_STATE_FLAG_OF_CONTENT_LOCATION_SET is true. Sorts _CLEAR_POSITION_ < x < _CLEAR_TAG_."
}
```
