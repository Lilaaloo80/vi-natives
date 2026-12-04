---
ns: MISC
aliases: ["_IS_SCRIPT_AREA_FLAG_SET", "_IS_SCRIPT_FLAG_OF_COMPOUND_SET"]
confidence: rage.tools r1-medium
---
## _IS_SCRIPT_STATE_BIT_OF_COMPOUND_SET

```c
// 0xF526872B6EA7D86B
BOOL _IS_SCRIPT_STATE_BIT_OF_COMPOUND_SET(Hash compound, int flag);
```

## Parameters
* **compound**:
* **flag**:

## Return value

## Research
```json
{
 "rva": "0x03C0EEF0",
 "calls": 133,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Tests bit n of the compound record bitset at +0, the word _SET_SCRIPT_STATE_BIT_OF_COMPOUND (0xBA02) sets/clears. Renamed from SCRIPT_FLAG to share the setter's noun; IsPrefetch<x<IsShockingEventInSphere holds."
}
```
