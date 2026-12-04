---
ns: MISC
aliases: ["_SET_LOCATION_SECONDARY_FLAG"]
confidence: rage.tools estimate low
---
## _SET_HIDDEN_CONTENT_LOCATION

```c
// 0x4B5929AFD4A6BC22
void _SET_HIDDEN_CONTENT_LOCATION(Hash p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD75F0",
 "calls": 282,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: claims the location for the running script then sets bit 2 of the content-location bitset +0x10 (141622710(entry,2,b,2)); bit 0 discovered, 1 unavailable, 4/5 active. Bit-2 meaning guessed; fits _SET_HELD_LOCATION < x < _SET_HOURS_."
}
```
