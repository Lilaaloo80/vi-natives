---
ns: GRAPHICS
aliases: ["_GET_VIEWABLE_PHOTO_ID"]
confidence: rage.tools estimate low
---
## _GET_USER_PHOTO_ID

```c
// 0xC271766EB1B0A56E
int _GET_USER_PHOTO_ID();
```

## Return value

## Research
```json
{
 "rva": "0x03C0CB40",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns the id of the first entry of the local photo list 0x1478cce70 whose owner matches the current owner id (SharedBy16 helper, 0 = any), 0 when none; shared.cs bails on 0. Sorts _GET_UNRESOLVED_..<x<GET_USINGNIGHTVISION."
}
```
