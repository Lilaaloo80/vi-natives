---
ns: VEHICLE
aliases: ["ARE_ANY_VEHICLE_WHEELS_DESTROYED"]
confidence: rage.tools r2-official
---
## ARE_WINGS_OF_PLANE_INTACT

```c
// 0x4563A26F481C4259
BOOL ARE_WINGS_OF_PLANE_INTACT(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A7ECC0",
 "calls": 16,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Checked: plane only (+0xFA==1), returns !(any part of the plane-info +0x60 list broken), separate from the control-panel walk; 2 cells->BOOL as GTA V; fits ArePlaneControlPanelsIntact<x<AssistedMovement..; scripts call it after PROPELLERS."
}
```
