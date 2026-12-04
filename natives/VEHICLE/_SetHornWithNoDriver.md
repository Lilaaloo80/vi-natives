---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_HORN_WITH_NO_DRIVER

```c
// 0xFED1D54B28B0B6C3
void _SET_HORN_WITH_NO_DRIVER(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8FD20",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: get-or-add scripted vehicle component 0x3000a byte +0x3E27 = bool; read only by 1421392c0, a driver-AI (0x30011) check it bypasses. coppatdown sets 1 right after SET_SIREN_WITH_NO_DRIVER. Noun not proven."
}
```
