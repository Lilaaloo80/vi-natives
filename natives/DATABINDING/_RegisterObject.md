---
ns: DATABINDING
aliases: ["_DATABINDING_REGISTER_OBJECT"]
confidence: rage.tools iter1-high
---
## _REGISTER_OBJECT

```c
// 0xA6F162820AC173A1
void _REGISTER_OBJECT(Hash p0, Any p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044CCEE0",
 "calls": 102,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "1459d4340 validates obj type (+0x18) in 0x149e24db0, allocates 0x4D8 binding (141cb7f30) in map 0x149e24948 (paired with _DATABINDING_UNREGISTER_OBJECT) and notifies UI (141b18260); 102 sites (acthub.cs:9071). Unprefixed C++ RegisterObject fits window."
}
```
