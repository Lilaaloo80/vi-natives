---
ns: PLAYER
aliases: ["_SET_EXPLOSIVE_WEAPON_CHEAT_FLAG"]
confidence: rage.tools estimate low
---
## _SET_EXPLOSIVE_AMMO_CHEAT

```c
// 0xFC2FB742A0E6A6F3
void _SET_EXPLOSIVE_AMMO_CHEAT(Player p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E90510",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: toggles bit 4 of the obfuscated cheat byte +0x10a of player-info +0x1080; story000 cheat 0x9EC773AE (mask 32) sets 1 only while the player holds weaponspec_shotgun_double_short (0xDD26FA33, decoded), else 0. Effect of the bit unread."
}
```
