---
ns: VEHICLE
aliases: ["_SET_VEHICLE_CAN_BREAK_PARTS", "_SET_VEHICLE_PARTS_DAMAGE_ENABLED"]
confidence: rage.tools r1-medium
---
## _SET_VEHICLE_PART_CAN_TAKE_DAMAGE

```c
// 0x5F3B5E8B3A87F93A
void _SET_VEHICLE_PART_CAN_TAKE_DAMAGE(Vehicle p0, BOOL toggle);
```

## Parameters
* **p0**:
* **toggle**:

## Research
```json
{
 "rva": "0x02B79320",
 "calls": 32,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Damage comp +0x2b0 bit0 = !toggle, read by 0xAB22 _CAN_VEHICLE_PARTS_TAKE_DAMAGE (as 0x763A bit2 pairs with _CAN_VEHICLE_PARTS_BE_DAMAGED). PARTS_ sorted after DAMAGE_STATE; CanTakeDamage fits CAN_BE_DAMAGED < x < DAMAGE_STATE."
}
```
