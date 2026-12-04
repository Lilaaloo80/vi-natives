---
ns: WEAPON
confidence: rage.tools estimate low
---
## _IS_WEAPON_SPECIAL

```c
// 0x265C17461535BA26
BOOL _IS_WEAPON_SPECIAL(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A8B8B0",
 "calls": 19,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: weapon item tag word +0x7c bit 9. Scripts group it with _IS_WEAPON_TASER (class 3), with launcher/molotov/taser exclusions, and as a threat beside IS_WEAPON_A_GUN and the launcher. Between _IS_WEAPON_SNIPER and 0xC76F; noun a guess."
}
```
