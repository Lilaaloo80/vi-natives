---
ns: PLAYER
aliases: ["_RESET_SPECIAL_ABILITY_MULTIPLIER"]
confidence: rage.tools r2-medium
---
## _RESET_SNEAK_PROXIMITY_MIN_DISTANCE

```c
// 0xA124491FF5466661
void _RESET_SNEAK_PROXIMITY_MIN_DISTANCE();
```

## Research
```json
{
 "rva": "0x04505DF0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "() zeroes global 149e24f14, the float 0x7CFB _SET_SNEAK_PROXIMITY_MIN_DISTANCE stores; its reader squares it vs a squared distance, 0=off: not a multiplier. Noun follows the setter. Fits ResetSneakNoiseRadius<x<ResetVehicleTypesSuppressed."
}
```
