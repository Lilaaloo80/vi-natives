---
ns: VEHICLE
aliases: ["_GET_NUMBER_OF_VEHICLES_TO_FOLLOWED_VEHICLE"]
confidence: rage.tools iter2-medium
---
## _GET_NUMBER_OF_VEHICLES_BETWEEN_LINKED_VEHICLES

```c
// 0x6B577B79D6CBA4DA
int _GET_NUMBER_OF_VEHICLES_BETWEEN_LINKED_VEHICLES(Vehicle p0, Vehicle p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04A84E80",
 "calls": 2,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "Follows the vehicle handle at driver-AI component +0x94 from the first vehicle up to maxSteps and returns the step at which the second is reached, -1 otherwise; tail/convoy scripts pass 2. Window GetNumberOfVehicleDoors<x<GetObjectList."
}
```
