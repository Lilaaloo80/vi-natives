---
ns: DATABINDING
aliases: ["_DATABINDING_IS_SOURCE_REGISTERED"]
confidence: rage.tools iter1-high
---
## _UI_IS_SOURCE_REGISTERED

```c
// 0x0621945AFE1CE937
BOOL _UI_IS_SOURCE_REGISTERED(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044CC510",
 "calls": 196,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x044CC510->FUN_1444d15c0 calls registry DAT_149e24db0 vtable+0x18(sourceHash)!=0 (shared with _DATABINDING_REGISTER_OBJECT/_REGISTER_TYPE); 196 calls guard singleton init in native.cs/scriptbase.cs; sits at end of UI_IS_* block right before UILOG_HAS_DISPLAYED."
}
```
