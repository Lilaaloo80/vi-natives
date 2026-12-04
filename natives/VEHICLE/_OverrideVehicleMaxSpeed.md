---
ns: VEHICLE
aliases: ["_SET_OVERRIDE_VEHICLE_MAX_SPEED"]
confidence: rage.tools iter1-high
---
## _OVERRIDE_VEHICLE_MAX_SPEED

```c
// 0xA647587907CCC565
void _OVERRIDE_VEHICLE_MAX_SPEED(Vehicle p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8C3B0",
 "calls": 49,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8C3B0(impl 0x4aa5ad0) for land/boat types (+0xfa mask 0x718d) writes clamp(speed*100/baseMax-100,-99,100) via GET_VEHICLE_ESTIMATED_MAX_SPEED helper 0x1453816e0 into +0x460; scripts pass 35..60f after MODIFY_VEHICLE_TOP_SPEED. True O..P band (MODIFY..RAISE)."
}
```
