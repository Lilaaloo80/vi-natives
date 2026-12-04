---
ns: GRAPHICS
aliases: ["_GET_WATER_CALMING_ENABLED"]
confidence: rage.tools exe-ghidra-official
---
## GET_USINGNIGHTVISION

```c
// 0x52ABE06D336CE110
BOOL GET_USINGNIGHTVISION();
```

## Return value

## Research
```json
{
 "rva": "0x03C0CB90",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "() -> BOOL: looks up active postfx entry hash 0xBA6F5E18 in list DAT_14ab76268 and tests it is running. The only caller calls GRAPHICS.SET_NIGHTVISION(0) when it is true. Official name in window, signature fits; modpapi agrees."
}
```
