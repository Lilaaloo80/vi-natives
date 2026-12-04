---
ns: PLAYER
aliases: ["_SET_PROTAGONIST_RELATIONSHIP_LEVEL_UPPER_BOUND"]
confidence: rage.tools r1-high
---
## _SET_RELATIONSHIP_VALUE_UPPER_BOUND

```c
// 0xB73A05ABFF4ED420
void _SET_RELATIONSHIP_VALUE_UPPER_BOUND(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04508900",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Manager +0x188 = value: the ceiling _SET_RELATIONSHIP_VALUE clamps +0x17c to (also capped at 100); the clear twin resets it to 100. Renamed from PROTAGONIST_RELATIONSHIP_LEVEL_* to share the getter's RELATIONSHIP_VALUE noun."
}
```
