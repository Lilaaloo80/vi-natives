---
ns: INVENTORY
aliases: ["_HAS_LOCAL_PLAYER_CHARACTER_INVENTORY"]
confidence: rage.tools iter2-medium
---
## _HAS_PLAYER_GOT_MISSION_INVENTORY

```c
// 0xFDF92E7C584EED5A
BOOL _HAS_PLAYER_GOT_MISSION_INVENTORY();
```

## Return value

## Research
```json
{
 "rva": "0x03E89110",
 "calls": 58,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "True when manager 0x14a922bd8 +0x7794==1 and the local player's inventory id (vfunc +8) is a reserved id 0xC0000006..8 (_INVENTORY_IS_RESERVED_INVENTORY_ID test); 57 sites gate mission inventory restores; window HAS_PED_RECENT..HAS_RESERVED."
}
```
