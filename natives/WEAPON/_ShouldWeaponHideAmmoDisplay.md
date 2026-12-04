---
ns: WEAPON
aliases: ["SHOULD_WEAPON_BE_DISCARDED_WHEN_SWAPPED"]
confidence: rage.tools exe-ghidra-medium
---
## _SHOULD_WEAPON_HIDE_AMMO_DISPLAY

```c
// 0x9AC287AEF48E7994
BOOL _SHOULD_WEAPON_HIDE_AMMO_DISPLAY(Hash weaponHash);
```

## Parameters
* **weaponHash**:

## Return value

## Research
```json
{
 "rva": "0x04A955C0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Looks up weapon info by hash and returns flag bit 0x4a (+0x7c bit 10), which the parser schema names NoAmmoDisplay; shared.cs returns early when it is set."
}
```
