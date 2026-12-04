---
ns: VEHICLE
aliases: ["_CLEAR_FORCED_VEHICLE_STATE", "_CLEAR_CUSTOM_VEHICLE_STATE"]
confidence: rage.tools r1-medium
---
## _CLEAR_CUSTOM_VEHICLE_ACCESS_FLAGS

```c
// 0xBF4D48DAFE1A0EC1
void _CLEAR_CUSTOM_VEHICLE_ACCESS_FLAGS(Vehicle p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A7F9C0",
 "calls": 14,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW noun: zeroes byte +0x3C00 of component 144dc4490, the byte 0x54C3 _SET_AUTHORIZED_VEHICLE_ACCESS_FLAGS writes (1/2/4/16/20). Takes the setter's ACCESS_FLAGS noun; 'Authorized' cannot sort after _CLEAR_CARGO_FROM_VEHICLE, Custom fits Cargo<x<Driving."
}
```
