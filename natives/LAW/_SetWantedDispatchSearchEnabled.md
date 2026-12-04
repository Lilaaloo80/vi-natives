---
ns: LAW
aliases: ["_SET_WANTED_INCIDENT_SEARCH_FLAG"]
confidence: rage.tools estimate low
---
## _SET_WANTED_DISPATCH_SEARCH_ENABLED

```c
// 0xD92913E9176047D0
void _SET_WANTED_DISPATCH_SEARCH_ENABLED(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E91C20",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: on a type-1 incident sets bit 61 of +0xb240 then reruns the search-state update (1413cd480, shared with _SET_WANTED_SUPPRESSED); introprologue calls it last in incident setup. Sorts _SET_WANTED_DISPATCH_RESPONSE_FLAG < x < _SET_WANTED_ESCAPE_TIME."
}
```
