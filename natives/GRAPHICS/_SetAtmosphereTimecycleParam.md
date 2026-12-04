---
ns: GRAPHICS
aliases: ["_SET_ANIMPOSTFX_STACK_WEIGHT", "_SET_ANIMPOSTFX_STACKHASH_SLOT_STRENGTH"]
confidence: rage.tools iter1-medium
---
## _SET_ATMOSPHERE_TIMECYCLE_PARAM

```c
// 0x547E6D1C1BBD6D88
void _SET_ATMOSPHERE_TIMECYCLE_PARAM(Hash p0, int p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C126B0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C126B0->0x03C28600: looks up timecycle modifier in 0x14ab468c0 (shared with SET_TIMECYCLE_MODIFIER & _SET_SCRIPTED_ENVIRONMENT_MODIFIER_BLEND), writes [0..1] float slot 0..2 in 0x14ab48d20; smugglerdeliverymission drives 'mission_smuggler_fh_storm'. Not animpostfx."
}
```
