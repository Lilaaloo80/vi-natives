---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_VEHICLE_CAN_PULL_OVER

```c
// 0x644FAD83099BCA80
void _SET_VEHICLE_CAN_PULL_OVER(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A92510",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: vehicle behaviour flag 56 (AI comp +0x14 bit24, notify 0x38); set 1 after TASK_VEHICLE_DRIVE_TO_DESTINATION sequences and beside SET_TRANSPORT_CONFIG_FLAG. Driving-AI noun guessed; sorts CanOperateLights..CanStartEngine."
}
```
