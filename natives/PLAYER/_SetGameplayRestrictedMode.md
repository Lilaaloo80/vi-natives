---
ns: PLAYER
aliases: ["_SET_CAN_PLAYER_SPECIAL_ABILITY_BE_USED"]
confidence: rage.tools estimate low
---
## _SET_GAMEPLAY_RESTRICTED_MODE

```c
// 0x8157FC4FAB4EF884
void _SET_GAMEPLAY_RESTRICTED_MODE(Player p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04506260",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: player-info +0x100A bit 6 = bool; heist/kidnap/drug-trip scripts set 1 beside PAUSE_CLOCK, config flag 668 and wanted-action inhibits, 0 in cleanup. Bit meaning unknown; rva before HUD::_SET_HUD_ENABLED."
}
```
