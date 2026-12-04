---
ns: PED
aliases: ["_GET_PED_UNCONSCIOUS_HEALTH_THRESHOLD"]
confidence: rage.tools iter2-high
---
## _GET_PED_UNDERWATER_BREATH_CONSUMED

```c
// 0x086F818A033CB95F
float _GET_PED_UNDERWATER_BREATH_CONSUMED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BCDAA0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Returns float +0x5F14 of comp 0x1A; _PLAYER_SET_BREATH_PERCENT_REMAINING writes it as max*(1-pct/100) and _GET_PED_UNDERWATER_BREATH_REMAINING returns max minus it; script tests <=0 before IS_PED_SWIMMING"
}
```
