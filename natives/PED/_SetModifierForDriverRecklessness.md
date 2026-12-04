---
ns: PED
aliases: ["_SET_MAX_SPEED_FACTOR_FOR_DRIVER", "_SET_DRIVER_RECKLESSNESS"]
confidence: rage.tools estimate low
---
## _SET_MODIFIER_FOR_DRIVER_RECKLESSNESS

```c
// 0x5C14911DCD0BCDF9
void _SET_MODIFIER_FOR_DRIVER_RECKLESSNESS(Ped p0, float value);
```

## Parameters
* **p0**:
* **value**:

## Research
```json
{
 "rva": "0x04506D30",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: writes float clamped 0..1 to +0x184 of ped AI comp 0x40 (after tension +0x174..0x180); robberboatchase sets 0.9 beside SET_DRIVER_ABILITY/AGGRESSIVENESS. SetDriver broke SetModifierForAiWeaponDamage<x<SetModifierPreset; behaviour unchanged."
}
```
