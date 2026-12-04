---
ns: MISC
confidence: rage.tools exe-ghidra-medium
---
## _IS_STATE_FLAG_OF_CONTENT_LOCATION_SET

```c
// 0x1F246A04BDDA99AE
BOOL _IS_STATE_FLAG_OF_CONTENT_LOCATION_SET(Hash locationHash, int flag);
```

## Parameters
* **locationHash**:
* **flag**:

## Return value

## Research
```json
{
 "rva": "0x03CD4AC0",
 "calls": 99,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Content-location record (142f04fe0), bit test of the bitset at +0x10 indexed by flag; scripts call 0xC663(loc, flag) to clear it only when this is set, and compare against a desired state before 0xF704(loc, flag)"
}
```
