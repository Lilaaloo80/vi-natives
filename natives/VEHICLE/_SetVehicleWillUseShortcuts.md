---
ns: VEHICLE
aliases: ["_SET_VEHICLE_WITNESS_REPORTS_DISABLED"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_WILL_USE_SHORTCUTS

```c
// 0x653CCE72EB25BF95
void _SET_VEHICLE_WILL_USE_SHORTCUTS(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A95070",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: comp 14502b780 AI flags +0x254 bit 16, next bit after SET_VEHICLE_WILL_TELL_OTHERS_TO_HURRY (bit 15, previous handler); iecarcrashtrappedinfire clears it on the crash car; noun guessed; sorts WILL_TELL..SET_VOLUME_COORDS"
}
```
