---
ns: MISC
confidence: rage.tools iter2-medium
---
## _FETCH_COMPOUND_SLOT_DATA

```c
// 0x5C9CF2457D368D8B
BOOL _FETCH_COMPOUND_SLOT_DATA(Hash p0, int p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03C08780",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Read twin of _COMMIT_COMPOUND_SLOT_DATA: same 142afaad0 slot lookup (record +0x38 slot 0, +0x48 slot 1), copies {u64,byte,byte} out, false for other slots; scripts fetch slots 0 and 1. Sorts _EVENT_SET_ < x < _FIND_."
}
```
