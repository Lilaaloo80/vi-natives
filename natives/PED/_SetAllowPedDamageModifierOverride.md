---
ns: PED
aliases: ["_SET_CAN_PED_FILTER_DAMAGE_TYPES", "_SET_ALLOW_HEALTH_PRESET_OVERRIDE"]
confidence: rage.tools estimate low
---
## _SET_ALLOW_PED_DAMAGE_MODIFIER_OVERRIDE

```c
// 0x88C196C67D49FB05
void _SET_ALLOW_PED_DAMAGE_MODIFIER_OVERRIDE(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BDD250",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: damage-modifier/health config record +0x1c8 = bool, next to the +0x1c4 bits 0x97A0 edits. Always paired with _SET_PED_DAMAGE_MODIFIER_PROFILE(hash or 0) and invincibility. Window SET_AI_MELEE..<x<_SET_BIT_IN_PED_HEALTH."
}
```
