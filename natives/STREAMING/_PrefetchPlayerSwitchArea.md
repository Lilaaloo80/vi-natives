---
ns: STREAMING
aliases: ["_PREFETCH_SWITCH_DESTINATION"]
confidence: rage.tools iter2-medium
---
## _PREFETCH_PLAYER_SWITCH_AREA

```c
// 0xF9E86A6458EF1A4B
void _PREFETCH_PLAYER_SWITCH_AREA(Vector3 p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04460B70",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Only when no player switch runs (shared check with IS_PLAYER_SWITCH_IN_PROGRESS) and flag 1476d4d68 (set by _START_*_SWITCH) is clear, hands the position to the switch manager 14265d0f0; story000 calls it on a timer. Verb inferred."
}
```
