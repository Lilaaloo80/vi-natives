---
ns: GRAPHICS
aliases: ["_DEACTIVATE_MOVABLE_LIGHTS"]
confidence: rage.tools estimate low
---
## _DEACTIVATE_SCRIPT_LIGHTS

```c
// 0x901C13EBF2873B42
void _DEACTIVATE_SCRIPT_LIGHTS();
```

## Research
```json
{
 "rva": "0x044FE1C0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: when light manager 0x14a02d000 is active: frees 0x90-stride light list +0x24/+0x28 and ped list +0x3C/+0x40, state 0, releases two streaming requests; twin of 0x8A1A; gamemodes calls before DEACTIVATE_GOAL_CONTEXT."
}
```
