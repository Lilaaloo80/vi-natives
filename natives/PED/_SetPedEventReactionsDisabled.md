---
ns: PED
aliases: ["_SET_PED_DECISION_MAKER_FLAG"]
confidence: rage.tools estimate low
---
## _SET_PED_EVENT_REACTIONS_DISABLED

```c
// 0xCA1DD9726ADFE8A4
void _SET_PED_EVENT_REACTIONS_DISABLED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C15A50",
 "calls": 14,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: event/decision-maker component 144fdf400 +0xd48 bit0 = toggle; scripts set 1/0 with _SUPPRESS/_UNBLOCK_PED_EVENT_TYPE, _SET_STATE_DECISION_MAKER_OVERRIDE and config flag 113. Window SET_PARTICLE_FX_OVERRIDE..SET_SCRIPT_GFX_DRAW_ORDER."
}
```
