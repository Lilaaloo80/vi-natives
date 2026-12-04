---
ns: PLAYER
aliases: ["_SET_PLAYER_DEAD_EYE_AURA_BY_HASH"]
confidence: rage.tools exe-ghidra-medium
---
## _OVERRIDE_SPECIAL_FOCUS_PRESET_FOR_PED

```c
// 0xD7A5B49889717E51
void _OVERRIDE_SPECIAL_FOCUS_PRESET_FOR_PED(Ped p0, int slot, Hash preset);
```

## Parameters
* **p0**:
* **slot**:
* **preset**:

## Research
```json
{
 "rva": "0x04504290",
 "calls": 5,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Writes the hash to +0xd4 of the ped's special-ability slot (+0x70 + slot*8 of the ability component); values include mission_bilfinale_specialfocus, cleared with 0 for slots 0 and 1. [RDR2 same native: _SET_PLAYER_DEAD_EYE_AURA_BY_HASH] [RDR2 same native: _SET_PLAYER_DEAD_EYE_AURA_BY_HASH] [RDR2 same native: _SET_PLAYE"
}
```
