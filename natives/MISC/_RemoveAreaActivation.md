---
ns: MISC
aliases: ["_REMOVE_EXTENSION_FROM_SCRIPT_AREA", "_REMOVE_AREA_EXTENSION"]
confidence: rage.tools estimate low
---
## _REMOVE_AREA_ACTIVATION

```c
// 0x5620AB87BC663474
void _REMOVE_AREA_ACTIVATION(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C1A340",
 "calls": 318,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: 143c1dcc0 removes and destroys the area's type-0xd extension that _ACTIVATE_SCRIPT_AREA (0x4C47) adds, then refreshes the shape; scripts pair them on the same _TAG_GET_AREA tags. DEACTIVATE cannot sort here (REGISTER_..FOR_ENTITY.._REMOVE_AREA)"
}
```
