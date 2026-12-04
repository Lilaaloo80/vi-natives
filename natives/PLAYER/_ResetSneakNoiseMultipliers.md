---
ns: PLAYER
aliases: ["_RESTORE_PLAYER_TARGETING_DISTANCES", "_RESET_SCRIPTED_PLAYER_MOVE_BLEND_RATIO_RANGE"]
confidence: rage.tools estimate low
---
## _RESET_SNEAK_NOISE_MULTIPLIERS

```c
// 0xEE166C178BAE6C3F
void _RESET_SNEAK_NOISE_MULTIPLIERS(Player p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04505D50",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: writes -1.0,-1.0 to +0x1464/+0x1468 of player-info +0x10C8, exactly the two floats _SET_SNEAK_NOISE_MULTIPLIERS (0xF876) sets; bankheistsetup cleanup with 0xE5D6 (+0x1460 reset). Twin-locked; noun shared with setter, guessed."
}
```
