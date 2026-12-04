---
ns: MISC
confidence: rage.tools exe-ghidra-medium
---
## _APPLY_PRESET_TO_SCRIPT_AREA

```c
// 0xD83ECC83805F6A82
BOOL _APPLY_PRESET_TO_SCRIPT_AREA(int area, Hash presetHash);
```

## Parameters
* **area**:
* **presetHash**:

## Return value

## Research
```json
{
 "rva": "0x03C18850",
 "calls": 340,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Script area + hash: looks the hash up in a table of item lists, clones each item into the area replacing extensions of the same type; returns found. 340 calls with _TAG_GET_AREA + constant hashes."
}
```
