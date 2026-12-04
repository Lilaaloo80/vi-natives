---
ns: STREAMING
confidence: rage.tools exe-ghidra-medium-official
---
## OVERRIDE_LODSCALE_THIS_FRAME

```c
// 0x903D65451CCA559A
void OVERRIDE_LODSCALE_THIS_FRAME(float scale);
```

## Parameters
* **scale**:

## Research
```json
{
 "rva": "0x04460A10",
 "calls": 34,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Stores the float at 14a15e204 and sets this-frame bit 2 in 14a15e238; scripts call it every frame with 1.0/0.5/0.7/2.05; matches GTA V OVERRIDE_LODSCALE_THIS_FRAME (void(float))"
}
```
