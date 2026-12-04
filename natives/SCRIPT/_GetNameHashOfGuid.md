---
ns: SCRIPT
confidence: rage.tools estimate low
---
## _GET_NAME_HASH_OF_GUID

```c
// 0xFDE509DAE3D96C66
int _GET_NAME_HASH_OF_GUID(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A84A50",
 "calls": 29,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: 2-cell GUID keyed (145258940) into content map DAT_14a922c08/c10, returns record int +0x10, 0 when absent; fed to _GET_ASSIGNED_LOCATION_SLOT_ID(x,-1). Sits _GET_MUD_LEVEL < x < _GET_NAVIGATION_POSITION..."
}
```
