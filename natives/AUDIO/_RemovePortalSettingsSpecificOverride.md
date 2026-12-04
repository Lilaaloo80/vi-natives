---
ns: AUDIO
aliases: ["_REMOVE_OVERRIDE_AUDIO_GAME_OBJECT", "_REMOVE_PORTAL_SETTINGS_ROOM_OVERRIDE"]
confidence: rage.tools estimate low
---
## _REMOVE_PORTAL_SETTINGS_SPECIFIC_OVERRIDE

```c
// 0xA6F645B457C34993
void _REMOVE_PORTAL_SETTINGS_SPECIFIC_OVERRIDE(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BF7F90",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: resolves arg2 as audio object type 0x96 and removes arg1's entry from map 149e57650 used by SET/REMOVE_PORTAL_SETTINGS_OVERRIDE; clubtowerblock undoes SET_PORTAL_SETTINGS_OVERRIDE(0x446DE55C,0xB1F2A4E8) with the same pair."
}
```
