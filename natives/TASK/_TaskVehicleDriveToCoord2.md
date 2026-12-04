---
ns: TASK
confidence: rage.tools iter1-high
---
## _TASK_VEHICLE_DRIVE_TO_COORD_2

```c
// 0x04EFA25D0FEF70FE
void _TASK_VEHICLE_DRIVE_TO_COORD_2(Vehicle p0, Vector3 p1, float p2, int p3, int p4, float p5, float p6);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:

## Research
```json
{
 "rva": "0x044C9090",
 "calls": 13,
 "arg_cells": 9,
 "return_cells": 0,
 "evidence": "0x044C9090->FUN_1444dab10 passes null Ped+Vehicle(ResolveVehicleRef)+Vector3+5 args to SharedBy2_TaskVehicleDriveToCoord; RDR3 _TASK_VEHICLE_DRIVE_TO_COORD_2 no-ped overload, NOT LONGRANGE; coastguardcargoship.cs passes _TAG_GET_VEHICLE; fits (CHASE..DRIVE_TO_COORD)."
}
```
