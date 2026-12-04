---
ns: VEHICLE
aliases: ["_LOCK_VEHICLE_INTERACTION"]
confidence: rage.tools exe-ghidra-official
---
## LOWER_CONVERTIBLE_ROOF

```c
// 0x2B04D92D74EB602D
void LOWER_CONVERTIBLE_ROOF(Vehicle p0, BOOL instantlyLower);
```

## Parameters
* **p0**:
* **instantlyLower**:

## Research
```json
{
 "rva": "0x04A8BAF0",
 "calls": 35,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Vehicle comp 0xC sets property 0xA20456F1=bool and 0x2071354C=0x33 (sibling 0x7B97 writes 0x32); scripts call it after IS_VEHICLE_A_CONVERTIBLE then ROLL_DOWN_WINDOWS; official GTA V name, (Vehicle,BOOL) fits, sorts before LOWER_FORKLIFT_FORKS."
}
```
