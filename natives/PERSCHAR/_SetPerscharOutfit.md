---
ns: PERSCHAR
confidence: verified-medium
---
## _SET_PERSCHAR_OUTFIT

```c
// 0x12E2F421D207632D
void _SET_PERSCHAR_OUTFIT(Hash perscharHash, Hash outfit);
```

Sets the scripted outfit of a persistent character, if the outfit is one that the character's definition lists. A spawned character's ped is refreshed to wear it.

### Behaviour
The game finds the character by its info hash and checks that the outfit hash is one of the outfits listed by the character's definition. When it is, the hash is stored as the character's scripted outfit, and the same is done for the character's child entries. If the character's ped exists, its appearance is refreshed. An unknown character, or an outfit the character does not list (including an outfit of another character), changes nothing. A second call with a listed outfit replaces the first.

The stored hash is read back with `_GET_PERSCHAR_OUTFIT` (0 when there is none) and removed with `_CLEAR_PERSCHAR_OUTFIT(perscharHash, outfit)`, which clears the field only when it still holds that outfit, as the game's own scripts do.

This is a different field from the one `_SET_ACTIVE_PERSCHAR_OUTFIT_HASH` writes: with the playable characters' active outfit (for example 0x9D26590D) the call changes nothing, because that outfit is not in the list of the character's definition.

### How the game uses it
Scripts that set up an ambient character call it just before configuring its ped, choosing the outfit from a state number (for example one of three outfits of `marv_carpenter`, or two outfits of the tattoo store clerks).

### Not tested
Only characters that are not spawned were tested, so the refresh of a spawned ped comes from reading the code.

## Parameters
* **perscharHash**: Info hash of the persistent character, as returned by `_GET_PERSCHAR_INFO_HASH` (for example `joaat('marv_carpenter')`).
* **outfit**: Hash of one of the outfits listed by the character's definition. Any other value is ignored.

## Examples
Dress a persistent character in one of its outfits

```lua
local perscharHash = joaat('marv_carpenter')
local outfit = 0x0BD8350E
SetPerscharOutfit(perscharHash, outfit)
print(GetPerscharOutfit(perscharHash) == outfit)
```

## Research
```json
{
 "rva": "0x04BDAE40",
 "calls": 28,
 "arg_cells": 2,
 "return_cells": 0
}
```
