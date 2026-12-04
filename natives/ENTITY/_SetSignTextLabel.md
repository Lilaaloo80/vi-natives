---
ns: ENTITY
confidence: rage.tools exe-ghidra-medium
---
## _SET_SIGN_TEXT_LABEL

```c
// 0xF109D710F4ED27E7
void _SET_SIGN_TEXT_LABEL(Entity p0, int slot, Hash textLabel);
```

## Parameters
* **p0**:
* **slot**:
* **textLabel**:

## Research
```json
{
 "rva": "0x03C162D0",
 "calls": 6,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "same entity text component and slot writer 141f657f0 as 0xE6A2; the string comes from the localized text lookup of the hash (empty when missing)"
}
```
