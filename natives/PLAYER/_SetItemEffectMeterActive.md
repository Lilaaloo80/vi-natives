---
ns: PLAYER
aliases: ["_SET_INTOXICATION_POSTFX_ENABLED", "_SET_GAMEPLAY_MODE_ACTIVE"]
confidence: rage.tools estimate low
---
## _SET_ITEM_EFFECT_METER_ACTIVE

```c
// 0x76399274BA3EB397
void _SET_ITEM_EFFECT_METER_ACTIVE(int p0, BOOL p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044C34B0",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: meter 0/1/3 flag bytes 149e24bc4/5/6, event 143332400, bus (meter,1,active,silent); boosts use event 0. Item-effect classes call (Method_10,1/0,p1). Exe order needs _SET_ITEM_COLOUR_TINT < x < _SET_ITEM_INTERACTION_CARRY_HASH; old name broke it."
}
```
