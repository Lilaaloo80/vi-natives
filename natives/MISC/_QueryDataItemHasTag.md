---
ns: MISC
confidence: rage.tools exe-ghidra-medium
---
## _QUERY_DATA_ITEM_HAS_TAG

```c
// 0xD4CB61185D342A33
BOOL _QUERY_DATA_ITEM_HAS_TAG(int tag, int item);
```

## Parameters
* **tag**:
* **item**:

## Return value

## Research
```json
{
 "rva": "0x045046D0",
 "calls": 15,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Finds the record by key and searches its u32 list (+0x4c count, +0x50 array) for the tag; scripts test GET_PED_QUALITY results for tags such as Legendary."
}
```
