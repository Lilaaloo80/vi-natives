---
ns: OBJECT
aliases: ["_IS_WORLD_ITEM_BUSY"]
confidence: rage.tools estimate low
---
## _IS_WORLD_ITEM_IN_USE

```c
// 0x744F16C49CD74411
BOOL _IS_WORLD_ITEM_IN_USE(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C0E90",
 "calls": 17,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: 2/1; object entities only (type 4), state test on the item component; scripts bail out or skip the item when true. Sorts _IS_WORLD_ITEM_CARRIED < x < _IS_WORLD_ITEM_INTERACTED_BY_PED (BUSY sorted before CARRIED)."
}
```
