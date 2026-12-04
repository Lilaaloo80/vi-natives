---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_VEHICLE_CRIME_RESPONSE_DISABLED

```c
// 0x7B82813A5F4CB43F
void _SET_VEHICLE_CRIME_RESPONSE_DISABLED(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A92690",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: comp 14502b780 flags +0x254 bit 7 (TELL_OTHERS_TO_HURRY is bit 15, 653C bit 16, E58D bit 5); cartelkidnap sets 1, introprison clears it once the player uses the car then tests wanted level; noun guessed"
}
```
