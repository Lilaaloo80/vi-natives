---
ns: OBJECT
aliases: ["_IS_PROP_STORAGE_OCCUPIED"]
confidence: rage.tools iter2-medium
---
## _IS_PROP_STORAGE_BUSY

```c
// 0xFEF0D2BC94A9ADF9
BOOL _IS_PROP_STORAGE_BUSY(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C14330",
 "calls": 29,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Entity -> prop-storage component (same slot as _HAS_PROP_STORAGE), 141745bf0: true if an item lacks a live handle or queues +0x34/+0x44 are non-empty; scripts return early when true before 0x4CE7. Window IsPointInAngledArea..IsReplicated."
}
```
