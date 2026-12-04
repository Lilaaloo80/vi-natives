---
ns: WEAPON
confidence: rage.tools estimate low
---
## _GET_MODIFIER_KEYS_OF_OBJECT

```c
// 0xA090BB4E508ADB54
BOOL _GET_MODIFIER_KEYS_OF_OBJECT(Object p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A848B0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: weapon object (comp shared with _GET_WEAPON_OBJECT_GUID/_GET_WEAPON_TYPE_FROM_OBJECT) +0x1f08 data: copies each listed entry's +0x20 key into the script array, true on success. Object twin of 0x63D7; sorts after _GET_MODIFIER_ITEM_KEYS."
}
```
