---
ns: PLAYER
aliases: ["_SET_PLAYER_LOOK_AT_ENTITY"]
confidence: rage.tools iter2-medium
---
## _SET_PLAYER_LEAD_AND_CONVERSE_TARGET

```c
// 0xAC416AA38CE5CC87
void _SET_PLAYER_LEAD_AND_CONVERSE_TARGET(Player p0, Entity p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04508070",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Player branch of the loop whose NPC branch runs TASK_LEAD_AND_CONVERSE on the same target: player comp +0x10c0 stores the target at +0x160, active +0x181, param byte +0x6b9; null clears. Window SET_PLAYER_INVINCIBLE..NOISE_MULTIPLIER."
}
```
