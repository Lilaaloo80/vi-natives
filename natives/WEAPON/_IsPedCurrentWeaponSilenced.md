---
ns: WEAPON
aliases: ["_IS_PED_CURRENT_WEAPON_HOLSTERED"]
confidence: rage.tools iter1-medium
---
## _IS_PED_CURRENT_WEAPON_SILENCED

```c
// 0x272EFAD142263DCA
BOOL _IS_PED_CURRENT_WEAPON_SILENCED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A89310",
 "calls": 13,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04A89310->0x04aa7f40: GTA V official (Ped)->BOOL; resolves CPed, weapon mgr +0x1410 active weapon instance (0 if unarmed), tests silenced flag bit 3 at +0x11c8 (suppressor check in scripts). Exact match in span-2 window IS_PED_CARRYING_WEAPON..IS_PED_IN_ANY_BOAT. [skeptic: Reads one undecoded flag bit of the equipped"
}
```
