---
ns: PLAYER
aliases: ["_RESTORE_PLAYER_TARGETING_RANGE", "_RESET_SCRIPTED_PLAYER_MOVE_BLEND_RATIO_SCALE"]
confidence: rage.tools estimate low
---
## _RESET_SNEAK_NOISE_RADIUS

```c
// 0xE5D63792B56C6889
void _RESET_SNEAK_NOISE_RADIUS(Player p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04505DA0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: writes -1.0 to player-info +0x10C8 obj +0x1460, the field 0x3AF1 (_SET_SNEAK_NOISE_RADIUS, 40.0) sets; bankheistsetup sets 0x3AF1 and 0xF876 together and resets with this and 0xEE16. Noun inherited from the setter."
}
```
