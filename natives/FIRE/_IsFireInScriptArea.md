---
ns: FIRE
confidence: rage.tools exe-ghidra-medium
---
## _IS_FIRE_IN_SCRIPT_AREA

```c
// 0x051A91985E653B3A
BOOL _IS_FIRE_IN_SCRIPT_AREA(int scriptArea, BOOL p1);
```

## Parameters
* **scriptArea**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C0EB00",
 "calls": 13,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(script area, bool) -> 144f1f810 area, then walks the bitmask pool DAT_14ab83ed0 (0x250-byte entries, active flag +0x124, position +0x20) and tests each position with the script-area test shared with _IS_EXPLOSION_IN_SCRIPT_AREA."
}
```
