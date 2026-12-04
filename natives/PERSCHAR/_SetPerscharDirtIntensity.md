---
ns: PERSCHAR
confidence: verified-high
---
## _SET_PERSCHAR_DIRT_INTENSITY

```c
// 0x8F569CB89CA9B778
void _SET_PERSCHAR_DIRT_INTENSITY(int perscharHash, float intensity);
```

Sets the dirt intensity of a persistent character, a value from 0 to 1 that the game's washing timer lowers step by step; it reads back through _GET_PLAYER_PERSCHAR_DIRT_INTENSITY.

### Range

The value is stored only when it is between 0.0 and 1.0 inclusive. Anything else (1.01, 1.5, 2.0, -0.5) is ignored silently: the call does not fail and the previous value is kept. The default is 1.0.

### Behaviour

The value is kept as it is set and does not fade by itself: it was unchanged after 2 seconds. In the game's scripts a timer lowers it by 0.01 every 100 ms and resets the character's dirt once it reaches 0; other places set it to 0 directly.

A perschar hash of 0 does nothing. Any persistent character can be addressed, and the value can be read back for another character such as `player_jason` (1.0 by default). No visible change on the character was seen when the value changed: this is a stored factor, and the dirt itself is changed by other natives.

### Perschar hash

Get it from the ped with `GetPerscharInfoHash(GetPerscharIndexFromPedIndex(ped))`, or use a hash such as `joaat('player_lucia')`.

## Parameters
* **perscharHash**: Hash of the persistent character, for example from GetPerscharInfoHash; 0 does nothing.
* **intensity**: New dirt intensity, 0.0 to 1.0; values outside this range are ignored.

## Examples
Set the player's dirt intensity to one half, then put it back

```lua
local perschar = GetPerscharInfoHash(GetPerscharIndexFromPedIndex(PlayerPedId()))
local original = GetPlayerPerscharDirtIntensity(perschar)
SetPerscharDirtIntensity(perschar, 0.5)
print(('dirt intensity %.2f -> %.2f'):format(original, GetPlayerPerscharDirtIntensity(perschar)))
SetPerscharDirtIntensity(perschar, 2.0)
print(('out of range, still %.2f'):format(GetPlayerPerscharDirtIntensity(perschar)))
SetPerscharDirtIntensity(perschar, original)
```

## Research
```json
{
 "rva": "0x03E90E90",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(perschar hash, float 0..1) -> void: 1427ca230 resolves the perschar ped and stores the float at +0xa4 of its component 144e586e0, then refreshes it (1450b6bd0); 0xD3772573BB676DDD returns that value (default 1.0); a script timer lowers it by 0.01 every 100 ms and calls _RESET_PERSCHAR_DIRT when it reaches 0, other sites set 0; intensity is a reading of that fade"
}
```
