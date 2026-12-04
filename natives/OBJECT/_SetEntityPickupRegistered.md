---
ns: OBJECT
aliases: ["_SET_ENTITY_ITEM_FLAG_20"]
confidence: rage.tools estimate low
---
## _SET_ENTITY_PICKUP_REGISTERED

```c
// 0x2C5AF4C43264E58B
void _SET_ENTITY_PICKUP_REGISTERED(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04C16C60",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: (entity, BOOL): same pickup component path as 0x1CA2, flag bit 20 of +0x28, refreshing the pickup when set; the arcade script sets it on a freshly created pickup object. Sorts after _SET_ENTITY_GHOSTED_FOR_TEAM."
}
```
