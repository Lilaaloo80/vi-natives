---
ns: MISC
aliases: ["_SET_SECTION_FLAG_OF_COMPOUND"]
confidence: rage.tools iter2-medium
---
## _SET_SCRIPT_STATE_BIT_OF_COMPOUND

```c
// 0xBA025254EF860BBA
void _SET_SCRIPT_STATE_BIT_OF_COMPOUND(Hash p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C16070",
 "calls": 11,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Sets/clears bit n of the compound record bitset at +0 that _IS_SCRIPT_FLAG_OF_COMPOUND_SET (0xF526) reads; script sets bits 0/1 on local-player entry and submits an event. Must sort after SET_SCRIPT_GFX_DRAW_ORDER."
}
```
