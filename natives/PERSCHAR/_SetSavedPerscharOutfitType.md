---
ns: PERSCHAR
confidence: verified-high
---
## _SET_SAVED_PERSCHAR_OUTFIT_TYPE

```c
// 0xF33E27C8D1F03DC0
void _SET_SAVED_PERSCHAR_OUTFIT_TYPE(Hash perschar, Hash outfit, int savedType);
```

Stores a 32-bit value, the saved type, on one outfit of a persistent character (Lucia or Jason). A call with an outfit or character the game does not know does nothing.

### What it changes

The game keeps, for each persistent character, a list of 16-byte outfit entries sorted by outfit hash. Each entry holds the outfit hash, the handle of the outfit collection (what `_GET_HANDLE_OF_PERSCHAR_OUTFIT` returns), the saved type, and a fourth value that this native leaves alone. This native finds the character, then the outfit, and overwrites the 32-bit saved type of that entry only. Nothing else in the character's data changes and the ped's clothes do not change on screen.

### Values

The value is stored as it is, whether it is a small integer or a full 32-bit hash. Scripts pass `0` or a hash (for example `0xCBE62F7C`). No getter reads it back; a vi-scripting script can read it with `Memory` if it needs to. The sibling `_SET_SAVED_PERSCHAR_OUTFIT_SOURCE` writes a neighbouring field of the same entry.

### How the game uses it

The game's scripts call it right after `_SET_HANDLE_OF_PERSCHAR_OUTFIT` stores a freshly requested outfit collection (with `0`, which resets the type), and again, next to `_SET_SAVED_PERSCHAR_OUTFIT_SOURCE`, when they apply an outfit to Lucia or Jason with a type of their own. The saved values belong to the character's outfit record; put back the value you found if you change it.

## Parameters
* **perschar**: Hash of the persistent character, such as `player_lucia` or `player_jason`. An unknown character makes the call do nothing.
* **outfit**: Hash of the outfit entry of that character to change (for example `0x3DB5F65A`). An outfit the character does not have makes the call do nothing.
* **savedType**: The 32-bit value to store as the saved type of that outfit; scripts pass 0 to reset it or a hash.

## Examples
Tag one of Lucia's outfits with a saved type

```lua
local perschar = 'player_lucia'
local outfit = 0x3DB5F65A
SetSavedPerscharOutfitType(perschar, outfit, 0xCBE62F7C)
```

## Research
```json
{
 "rva": "0x03E915E0",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "estimate": "PERSCHAR::_SET_SAVED_PERSCHAR_OUTFIT_TYPE",
 "estimate_confidence": "low",
 "estimate_evidence": "Same perschar/outfit lookup as 0x5DEA but writes entry+0x8; scripts reset it to 0 after re-requesting the outfit collection with _SET_HANDLE_OF_PERSCHAR_OUTFIT. Field meaning unknown."
}
```
