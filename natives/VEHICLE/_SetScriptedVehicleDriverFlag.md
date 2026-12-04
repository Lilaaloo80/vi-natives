---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_SCRIPTED_VEHICLE_DRIVER_FLAG

```c
// 0xD5DF19643D726C73
void _SET_SCRIPTED_VEHICLE_DRIVER_FLAG(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A912D0",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: vehicle AI component 0x30011 flags +0x10 bit 3 stored inverted, notify 3; race and protected-vehicle setups pass 0 beside SET_VEHICLE_IS_RACING and damage proofing. Noun guessed."
}
```
