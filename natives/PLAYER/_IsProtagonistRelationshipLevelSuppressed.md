---
ns: PLAYER
aliases: ["_IS_PROTAGONIST_SWITCH_DISABLED"]
confidence: rage.tools iter2-medium
---
## _IS_PROTAGONIST_RELATIONSHIP_LEVEL_SUPPRESSED

```c
// 0xD91F18C8268DCF73
BOOL _IS_PROTAGONIST_RELATIONSHIP_LEVEL_SUPPRESSED();
```

## Return value

## Research
```json
{
 "rva": "0x04503840",
 "calls": 29,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Returns manager 0x14a94b7a8 byte +0x190, one of two bytes (+0x191 = _LEVEL_LOCKED) that block _SET_PROTAGONIST_RELATIONSHIP_CURRENT_LEVEL; scripts refuse partner activities and pick Low dialogue when set. Between _LEVEL_MIN and _VALUE_MAXED"
}
```
