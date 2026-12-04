---
ns: GRAPHICS
aliases: ["_GET_WAVES_ENABLED"]
confidence: rage.tools exe-ghidra-official
---
## GET_USINGSEETHROUGH

```c
// 0x0B15CA92A2856813
BOOL GET_USINGSEETHROUGH();
```

## Return value

## Research
```json
{
 "rva": "0x03C0CBE0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "() -> BOOL: same postfx list check as GET_USINGNIGHTVISION with hash 0x26B87DAC, the adjacent handler. Caller then calls 0xC9A1158E(0), a setter sorted just before SET_TIMECYCLE_MODIFIER (fits SET_SEETHROUGH). Official name; modpapi agrees."
}
```
