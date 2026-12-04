---
ns: VEHICLE
aliases: ["_UNLOCK_VEHICLE", "_UNASSIGN_ALL_VEHICLE_SLOTS"]
confidence: rage.tools iter1-medium
---
## _UNREGISTER_ALL_VEHICLE_STUCK_TIMEOUTS

```c
// 0x658EC017F69F28BD
void _UNREGISTER_ALL_VEHICLE_STUCK_TIMEOUTS(Vehicle p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A96A80",
 "calls": 29,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04A96A80->144a98f30 zeroes all 4 u32 slots +0x230..+0x23C on vehicle comp 144db7a10, undoing _REGISTER_VEHICLE_STUCK_TIMEOUT (0X1AD3930C68CFA872) & pairing with 0X3662484A019EC053; airportheistfinale calls right after REMOVE_VEHICLE_STUCK_CHECK. Fits TRIGGER_TRAIN_*..USE_*."
}
```
