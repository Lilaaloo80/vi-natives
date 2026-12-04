---
ns: INVENTORY
aliases: ["_INVENTORY_QUERY_IS_LOCAL_ID", "_INVENTORY_IS_RUNTIME_INVENTORY_ID"]
confidence: rage.tools estimate low
---
## _INVENTORY_IS_RESTRICTED_INVENTORY_ID

```c
// 0xB565F6212F904127
BOOL _INVENTORY_IS_RESTRICTED_INVENTORY_ID(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8AC30",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: id class valid (140b7cb70) and top byte 0xD0; exact negation of 0xDFD7, so Restricted/Unrestricted twin fits IsReserved<X<IsScript (exe) and the official window. shared picks it inside the tutorial session, 0xDFD7 outside"
}
```
