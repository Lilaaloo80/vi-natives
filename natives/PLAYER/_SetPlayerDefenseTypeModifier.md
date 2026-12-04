---
ns: PLAYER
aliases: ["SET_PLAYER_DEFENSE_TYPE_MODIFIER"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_PLAYER_DEFENSE_TYPE_MODIFIER

```c
// 0x1AC032FA6C0B6635
void _SET_PLAYER_DEFENSE_TYPE_MODIFIER(int player, int damageType, float modifier);
```

## Parameters
* **player**:
* **damageType**:
* **modifier**:

## Research
```json
{
 "rva": "0x04507DB0",
 "calls": 34,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "player -> damage-rule object (shared with SET_PLAYER_VEHICLE_DEFENSE_MODIFIER/_SET_PED_DAMAGE_RULE), writes float at +0xe4 + type*0xc for type < 19; scripts pass (player, 10, 0) then restore 1.0f; third-party dump name"
}
```
