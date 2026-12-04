---
ns: GRAPHICS
aliases: ["_SET_SEETHROUGH"]
confidence: rage.tools iter1-medium
---
## _SET_THERMAL_VISION_ACTIVE

```c
// 0xC9A1158E603136A2
void _SET_THERMAL_VISION_ACTIVE(BOOL toggle);
```

## Parameters
* **toggle**:

## Research
```json
{
 "rva": "0x03C164E0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03C164E0->143c236b0 starts/stops postfx 0x26b87dac (prio 0x14) and writes state byte 148528160 (1/0); coastguardcargoship.cs calls (0) when GET_USINGSEETHROUGH() is true; exact GTA V/Gen9 official GRAPHICS::SET_SEETHROUGH in window. [skeptic: Postfx toggle fits, but 14 GRAPHICS handlers lie between lo and it; SetScri"
}
```
