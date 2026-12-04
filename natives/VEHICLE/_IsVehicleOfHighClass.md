---
ns: VEHICLE
confidence: rage.tools exe-ghidra-medium
---
## _IS_VEHICLE_OF_HIGH_CLASS

```c
// 0x9C80E5122448EE26
BOOL _IS_VEHICLE_OF_HIGH_CLASS(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A8A3C0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Archetype +0x1e0 class level >= [0x147c32c40], damage (144fb3e40) <= threshold and dirt +0xa4 <= 0.8; opposite test of 0x9A0C, used by motelmontage to choose a compliment line."
}
```
