---
ns: VEHICLE
aliases: ["_TRIGGER_VEHICLE_CONTROL_INPUT"]
confidence: rage.tools iter2-medium
---
## _STOP_VEHICLE_CONTROL_INPUT_MODIFIER

```c
// 0xA6B7FAA17851B238
void _STOP_VEHICLE_CONTROL_INPUT_MODIFIER(Vehicle p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03808370",
 "calls": 37,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Same control input modifier list as 0xD37D: finds the id and, when entry +0x38 == 1, sets +0x45 (stop request). Scripts call it to end the effect (motelambulance, nakedjohn); sorts after START."
}
```
