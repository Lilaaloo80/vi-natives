---
ns: STREAMING
aliases: ["_CLEAR_HANDOFF_STATE"]
confidence: rage.tools estimate low
---
## _CLEAR_HANDOFF_SWITCH_STATE

```c
// 0x56BA69A9C1652B41
void _CLEAR_HANDOFF_SWITCH_STATE();
```

## Research
```json
{
 "rva": "0x0445CDD0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: if 1476d4d68 (set by the _START_PLAYER_*_SWITCH natives) is 1 and no switch runs, clears it and +0x40/+0x50/+0x58, calls the SET_NO_LOADING_SCREEN core and resets the IPL flag lists 147c26164/124; story000 cleanup."
}
```
