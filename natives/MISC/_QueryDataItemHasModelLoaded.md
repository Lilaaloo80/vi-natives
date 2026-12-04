---
ns: MISC
confidence: rage.tools exe-ghidra-medium
---
## _QUERY_DATA_ITEM_HAS_MODEL_LOADED

```c
// 0x6123E19EF13A5583
BOOL _QUERY_DATA_ITEM_HAS_MODEL_LOADED(int item);
```

## Parameters
* **item**:

## Return value

## Research
```json
{
 "rva": "0x04504670",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Resolves the record's model (+0) via the archetype map and returns its streaming state (HAS_MODEL_LOADED path, scenario/ped variants by type byte +0x99); scripts poll it after 0xDF53 and HAS_MODEL_LOADED."
}
```
