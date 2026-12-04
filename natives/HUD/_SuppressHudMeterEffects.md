---
ns: HUD
aliases: ["_SET_MINIMAP_SCRIPT_OVERRIDE"]
confidence: rage.tools estimate low
---
## _SUPPRESS_HUD_METER_EFFECTS

```c
// 0xC153EA3E71DE8BD8
void _SUPPRESS_HUD_METER_EFFECTS(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C2870",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: broadcasts (-1 = all meters, event 4, bool) on HUD meter bus 149e24ba0. Status-effect manager sets f_29 + calls (1) on goal context 0xCCAB18E9, (0) on exit; f_29 makes effects apply silently. Was _SET_MINIMAP_SCRIPT_OVERRIDE (no minimap link)."
}
```
