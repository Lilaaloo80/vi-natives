---
ns: PERSCHAR
confidence: verified-medium
---
## _GET_PERSCHAR_OUTFIT

```c
// 0x8213FCAC2369AA2B
Hash _GET_PERSCHAR_OUTFIT(Hash perscharHash);
```

Returns the outfit hash currently stored for a persistent character by _SET_PERSCHAR_OUTFIT, or 0 when none is stored or the character is unknown.

The value is read from the character's record. `_SET_PERSCHAR_OUTFIT(character, outfit)` writes it and `_CLEAR_PERSCHAR_OUTFIT(character, outfit)` sets it back to 0 when it still equals `outfit`.

### Player characters
For `player_lucia` and `player_jason` the result is 0, and `_SET_PERSCHAR_OUTFIT` stores nothing for the outfits they have collections under (`0x9D26590D`, `0xD7DCBFC1`, `0xEBB951C3`, `0x1116FCCB`, `0x3DB5F65A`, `0x765D2DBE`): the setter only keeps outfits that belong to the character's definition. The worn outfit of the player is read with `_GET_ACTIVE_PERSCHAR_OUTFIT_HASH`.

### Other characters
For story characters that scripts dress with `_SET_PERSCHAR_OUTFIT` (`cal`, `hotel_playboy`, `jaylah`), the outfit given to the setter is read back unchanged. An outfit that is not one of the character's own is not stored and the result stays 0.

Scripts use it to compare the stored outfit with a wanted one, or to clear whatever outfit a character has with `_CLEAR_PERSCHAR_OUTFIT(character, _GET_PERSCHAR_OUTFIT(character))`.

## Parameters
* **perscharHash**: Hash of the persistent character, such as joaat('cal').

## Return value
The outfit hash stored for the character, or 0.

## Examples
Store an outfit for a character, read it back and clear it

```lua
local character = joaat('cal')
local outfit = 0x12582396
SetPerscharOutfit(character, outfit)
local current = GetPerscharOutfit(character)
print(('Outfit of the character: 0x%08X'):format(current))
ClearPerscharOutfit(character, outfit)
```

## Research
```json
{
 "rva": "0x04BCDFE0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1
}
```
