---
ns: STREAMING
aliases: ["IS_ENTITY_IN_GAMEPLAY_CAM_VIEW"]
confidence: rage.tools estimate low
---
## _SUBMIT_GUID_REQUEST

```c
// 0xD439F72934628532
BOOL _SUBMIT_GUID_REQUEST(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD94E0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: Guid -> id (map 0x147ed5820); finds its 0x50 record in manager 0x1499aa6b8 table +0x228, checks loaded state, acquires it and appends to list +0x20 that 0x8220 removes from; returns 1 on success or no id. One gamemodes setup call."
}
```
