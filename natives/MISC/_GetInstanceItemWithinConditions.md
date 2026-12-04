---
ns: MISC
aliases: ["_GET_INSTANCE_ITEM_IS_LOADED", "_GET_INSTANCE_ITEM_WAITING_FOR_CONTENT"]
confidence: rage.tools estimate low
---
## _GET_INSTANCE_ITEM_WITHIN_CONDITIONS

```c
// 0x898283EB3310D61C
BOOL _GET_INSTANCE_ITEM_WITHIN_CONDITIONS(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A83660",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: instance pool 14a922ec8 handle -> record GUID -> content map 14a922c08; true if no entry, else evaluates the entry's kind-2 conditions (0xE540 evaluator). gamemodes returns 5 when true after _SET_INSTANCE_STATE. Sorts after _GET_INSTANCE_ITEM_VALID."
}
```
