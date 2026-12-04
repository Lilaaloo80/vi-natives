---
ns: VEHICLE
aliases: ["_IS_VEHICLE_GROUNDED"]
confidence: rage.tools estimate low
---
## _IS_VEHICLE_GRAPHICS_READY

```c
// 0x070E39257F4E0EF0
BOOL _IS_VEHICLE_GRAPHICS_READY(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A8A100",
 "calls": 58,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: item comp 0x1e +0x4fc clear, stream/draw comp 144e34680 loaded (145038660 +0xd9 under lock), and +0x4b0==+0x4b4 (requested==applied). Scripts wait on it with _IS_VEHICLE_READY_FOR_USE before collision/placement. Window GoingBackwards..HandbrakeOn."
}
```
