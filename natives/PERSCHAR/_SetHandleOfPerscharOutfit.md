---
ns: PERSCHAR
confidence: rage.tools exe-behaviour-medium
---
## _SET_HANDLE_OF_PERSCHAR_OUTFIT

```c
// 0xBCDD1890C94DD6E5
BOOL _SET_HANDLE_OF_PERSCHAR_OUTFIT(Hash perscharHash, int outfitCollection, Hash outfitHash);
```

Makes an outfit collection the one a persistent character holds for a given outfit hash, releasing the collection that was held before; returns true when the pair is stored.

### What it does

A persistent character keeps one outfit collection handle for each of its outfit hashes (`_GET_HANDLE_OF_PERSCHAR_OUTFIT` reads it). This native replaces that handle. It only updates an entry that already exists: the character and the outfit hash must both be known to the game, otherwise it returns false.

When the new handle differs from the one stored, the game releases the previous collection itself. The game's scripts therefore request a collection, fill it, and pass it here; a few of them release the old collection first.

### Refusals

It returns false, and changes nothing, when:

- the handle is -1;
- the handle is already held by another outfit of the same character, or by another character;
- the character hash is 0 (tested), or is not a known character (from the code);
- the outfit hash is not one the game knows (from the code).

Storing the handle that is already stored returns true and changes nothing.

### Danger

Replacing the collection held for the player's active outfit with a new collection holding the same three items returned true and updated the stored handle, and the game crashed immediately afterwards while the new collection was being read. Do not replace the handle of the player's current outfit from a script. The refusals and the no-change case above were tested without a problem.

## Parameters
* **perscharHash**: Hash of the persistent character, for example `joaat('player_lucia')` or the value of GetPerscharInfoHash.
* **outfitCollection**: Handle of the outfit collection to store, as returned by RequestOutfitCollection.
* **outfitHash**: Hash of the outfit the handle is stored for, for example the value of GetActivePerscharOutfitHash.

## Return value
True when the handle was stored (or was already stored), false when it was refused.

## Research
```json
{
 "rva": "0x03E90780",
 "calls": 26,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(perschar hash, collection handle, outfit hash) -> bool: FUN_143e96300 refuses when the outfit is perschar-held (FUN_142776b30) and a perschar or outfit is given, else FUN_1427c4960 checks the outfit key (FUN_142778150) and writes the pair into the perschar record (DAT_1478aba10, 0x948); scripts pass _REQUEST_OUTFIT_COLLECTION() as the handle; setter of _GET_HANDLE_OF_PERSCHAR_OUTFIT (0x0E21), und"
}
```
