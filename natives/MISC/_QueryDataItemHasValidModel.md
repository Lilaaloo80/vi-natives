---
ns: MISC
confidence: rage.tools exe-ghidra-medium
---
## _QUERY_DATA_ITEM_HAS_VALID_MODEL

```c
// 0xB48A4EDED52CC46D
BOOL _QUERY_DATA_ITEM_HAS_VALID_MODEL(int item);
```

## Parameters
* **item**:

## Return value

## Research
```json
{
 "rva": "0x04504730",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Finds the record and checks its model resolves in the archetype map or the model index (IS_MODEL_VALID path); scripts call it on a ped quality before 0xA0FF."
}
```
