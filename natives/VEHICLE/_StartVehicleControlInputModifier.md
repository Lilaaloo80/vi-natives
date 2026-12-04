---
ns: VEHICLE
aliases: ["_START_VEHICLE_CONTROL_INPUT"]
confidence: rage.tools iter2-medium
---
## _START_VEHICLE_CONTROL_INPUT_MODIFIER

```c
// 0xD37DE96EBD7E76AF
void _START_VEHICLE_CONTROL_INPUT_MODIFIER(Vehicle p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03808310",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Control input component list (+0x9c count, +0xa0 0x48-byte entries): finds the id, sets +0x44 active and +0x3c start time from the game timer. Called right after 0x15A3 _ADD_VEHICLE_CONTROL_INPUT_MODIFIER; sorts ADD < x < STOP."
}
```
