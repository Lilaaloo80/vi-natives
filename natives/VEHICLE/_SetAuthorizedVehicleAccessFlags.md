---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_AUTHORIZED_VEHICLE_ACCESS_FLAGS

```c
// 0x54C380911DBA2857
void _SET_AUTHORIZED_VEHICLE_ACCESS_FLAGS(Vehicle p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8E3E0",
 "calls": 201,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: get-or-add scripted vehicle component 0x3000a (holds the _SET_ENTITY_ACCESS_TO_VEHICLE list) byte +0x3C00 = flags (1,2,4,16,20); access check 144dc8b00 tests bit 4; 0xBF4D48DAFE1A0EC1 zeroes the byte. Noun guessed."
}
```
