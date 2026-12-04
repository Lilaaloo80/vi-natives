---
ns: DATABINDING
aliases: ["DATABINDING_IS_ENTRY_VALID", "_DATABINDING_REGISTER_TYPE"]
confidence: rage.tools iter1-high
---
## _REGISTER_TYPE

```c
// 0x5AF1636DA00F3260
BOOL _REGISTER_TYPE(Any type);
```

## Parameters
* **type**:

## Return value

## Research
```json
{
 "rva": "0x044CD140",
 "calls": 230,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "1420f41d0 on databinding registry 0x149e24db0 resolves script type via 14133bd70 and returns vtable+8 BOOL; 230 generated databinding classes call it in Method_4(this.GetType()) beside 0x471E. Unprefixed C++ RegisterType fits window after RegisterTypeField."
}
```
