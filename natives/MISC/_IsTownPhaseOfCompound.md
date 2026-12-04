---
ns: MISC
aliases: ["_IS_TOP_STATE_OF_COMPOUND"]
confidence: rage.tools estimate low
---
## _IS_TOWN_PHASE_OF_COMPOUND

```c
// 0x8BAF5C1B28EA8D8D
BOOL _IS_TOWN_PHASE_OF_COMPOUND(Hash compound, Hash state);
```

## Parameters
* **compound**:
* **state**:

## Return value

## Research
```json
{
 "rva": "0x03C0F260",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: compound record +0x58 == hash; +0x58 is the prioritised state _SET_TOWN_PHASE_OF_COMPOUND (0x7794) stores (ie_bnkrg, guardconfront). Setter window forbids TOP_*, so getter takes its noun; fits IsThisGameMode..IsTracked."
}
```
