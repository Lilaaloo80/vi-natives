---
ns: MISC
confidence: rage.tools iter2-medium
---
## _SET_ACTIVITY_TYPE_ENABLED

```c
// 0xE92A63AAFC1B8176
void _SET_ACTIVITY_TYPE_ENABLED(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8DD10",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Type >= 2: sets/clears bit in bitset 0x147bd6178 and on change adds/removes the type in map 0x14a922da8 (read by 0xAE0C) and queue 0x14a922e20. story000 enables 4 on start, disables on end. Noun inferred."
}
```
