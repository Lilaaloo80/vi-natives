---
ns: PERSCHAR
aliases: ["_GET_PLAYER_CHARACTER_MODEL_SCALE"]
confidence: verified-high
---
## _GET_PLAYER_PERSCHAR_DIRT_INTENSITY

```c
// 0xD3772573BB676DDD
float _GET_PLAYER_PERSCHAR_DIRT_INTENSITY(int perscharHash);
```

Returns how strongly the dirt of a persistent character shows, from 1.0 (unchanged, the default) down to 0.0 (hidden).

The value is the dirt intensity stored on the character's ped, the one `_SET_PERSCHAR_DIRT_INTENSITY` writes. It is 1.0 until a script lowers it.

### Defaults
When the character has no ped or the hash is 0 or unknown, the native returns 1.0.

### Typical use
The game's own scripts wash a character gradually: they read the intensity, subtract 0.01 every 100 ms and write it back with `_SET_PERSCHAR_DIRT_INTENSITY` while it is above 0. Another script reads it and calls `_RESET_PERSCHAR_DIRT` when it is below 1.0.

The character's body dirt itself (`_GET_PED_DIRT_LEVEL`) is a separate value.

## Parameters
* **perscharHash**: Hash of the persistent character, such as the value returned by _GET_PLAYER_CHARACTER_HASH.

## Return value
The dirt intensity of the character as a float, 1.0 by default.

## Examples
Read the dirt intensity of the player character

```lua
local perschar = GetPlayerCharacterHash(GetPlayerIndex())
local intensity = GetPlayerPerscharDirtIntensity(perschar)
print(('Dirt intensity of the player character: %.2f'):format(intensity))
```

## Research
```json
{
 "rva": "0x03E86DA0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "perschar hash -> ped (dirt shared helper) -> appearance float +0xa4, default 1.0; scripts compare <1.0 then _RESET_PERSCHAR_DIRT, or subtract 0.01 and _SET_PERSCHAR_DIRT_INTENSITY. Window after GET_PLAYER_DISMOUNT_TIMESTAMP forces the PLAYER prefix.",
 "estimate": "PLAYER::_GET_PLAYER_CHARACTER_MODEL_SCALE",
 "estimate_confidence": "low",
 "estimate_evidence": "confidence:low: 1427ca320: character hash -> ped (145168730), appearance component 7 (1450a16e0) layers present -> archetype info 144e586e0 +0xa4 float, default 145fc6ed8"
}
```
