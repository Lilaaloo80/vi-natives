---
ns: ITEMDATABASE
aliases: ["_GET_MODIFIER_LIST"]
confidence: rage.tools iter2-medium
---
## _GET_MODIFIER_TAGS

```c
// 0x505F442D9B201ACE
BOOL _GET_MODIFIER_TAGS(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A84980",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Same table 14a922f40 as 0x8C34; copies the record's +0x30 list, the list 0x5E72 matches against its tag filter and model-tag natives share. Window GetModifierKeysOfWeapon<x<GetMudLevel. Called with 0x8C34 on mod kit items."
}
```
