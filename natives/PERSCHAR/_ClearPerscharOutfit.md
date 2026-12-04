---
ns: PERSCHAR
confidence: verified-high
---
## _CLEAR_PERSCHAR_OUTFIT

```c
// 0x2D409706ACA59955
void _CLEAR_PERSCHAR_OUTFIT(int perscharHash, int outfit);
```

Clears the outfit stored for a persistent character, but only if that outfit is the one currently stored. The stored value, which _GET_PERSCHAR_OUTFIT reads, goes back to 0.

### Behaviour

The native looks up the character's record by its hash and compares the stored outfit hash with `outfit`. When they are equal, the stored hash is set to 0, the record's change callback is invoked if it has one, and the same comparison is repeated on each of the record's child records. When they differ, nothing happens and the children are not visited. An unknown character is ignored.

The value it resets is the one written by _SET_PERSCHAR_OUTFIT and read by _GET_PERSCHAR_OUTFIT. It is not the active outfit returned by _GET_ACTIVE_PERSCHAR_OUTFIT_HASH.

### Usage in scripts

Game scripts always guard the call: they read the stored outfit with _GET_PERSCHAR_OUTFIT and clear it only when it equals the outfit they had set earlier (or the one a ped currently wears, from _GET_EQUIPPED_OUTFIT_FOR_PED), so one script cannot wipe an outfit set by another.

## Parameters
* **perscharHash**: Hash of the persistent character, for example the hash of "marv_carpenter" or "player_lucia".
* **outfit**: Outfit hash to clear. The stored outfit is only reset when it equals this value.

## Examples
Clear a character's stored outfit if it is still the one you set

```lua
local perschar = joaat('marv_carpenter')
local outfit = 0x0BD8350E
SetPerscharOutfit(perschar, outfit)
if (GetPerscharOutfit(perschar) == outfit) then
    ClearPerscharOutfit(perschar, outfit)
end
print(GetPerscharOutfit(perschar))
```

## Research
```json
{
 "rva": "0x04BC8720",
 "calls": 12,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(perschar info hash, outfit hash): FUN_144fcd1c0 perschar record, FUN_141b8b510 sets +0x14 to 0 when it equals the outfit and recurses into children +0x130/+0x138; scripts call it as if(_GET_PERSCHAR_OUTFIT(p)==o) X(p,o); sorts between CLEAR_PED_WETNESS and CLEAR_RAGDOLL_BLOCKING_FLAGS"
}
```
