---
ns: MISC
confidence: rage.tools estimate low
---
## _GET_APPEARANCE_OF_OUTFIT_COLLECTION

```c
// 0xAFA09F8BEEEE7FB7
Entity _GET_APPEARANCE_OF_OUTFIT_COLLECTION(int outfitCollection);
```

Returns the 12-byte appearance handle stored in a loaded outfit collection, or the game's default (empty) appearance when the handle is -1, stale, or the collection is not loaded.

### Return value

The result is a 12-byte value, handed to Lua as one two-cell `Entity`-shaped value: the first cell holds the first 8 bytes and the second cell the last 4. Game scripts pass it unchanged to the ped-creation routine as the appearance to give the new ped, next to the model name of a persistent character.

### When the real value is returned

The handle is an outfit-collection handle whose low 16 bits index the collection. A `-1` index returns the default value straight away. Otherwise the collection record is looked up and, only when both of its loaded flags are set, its 12-byte appearance is copied; in every other case (unknown or stale handle, collection not loaded yet) the default value is returned. The default is read from two fixed words in the game image: 8 zero bytes then `0xFF030025`.

### Loaded collections

Collections become loaded only through the asynchronous fill natives (`_FILL_OUTFIT_COLLECTION_ASYNC`), whose task a Lua script cannot wait on. Collections that a script creates synchronously (`_REQUEST_OUTFIT_COLLECTION`, `_COPY_APPEARANCE_OF_PED_TO_OUTFIT_COLLECTION`, a persistent character's outfit handle) are not loaded, so from Lua the result is always the default value.

### Usage in the scripts

A single script builds a persistent character's outfit collection (asynchronously), reads this appearance from it, passes it to the ped-creation routine and releases the collection.

## Parameters
* **outfitCollection**: Handle of an outfit collection, as returned by `_REQUEST_OUTFIT_COLLECTION`. -1 returns the default appearance.

## Return value
A 12-byte appearance value copied from the collection when it is loaded, otherwise the default appearance (8 zero bytes followed by 0xFF030025).

## Research
```json
{
 "rva": "0x03E84BB0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 2,
 "estimate": "MISC::_GET_APPEARANCE_OF_OUTFIT_COLLECTION",
 "estimate_confidence": "low",
 "estimate_evidence": "int16 outfit-collection handle -> 12-byte value copied from the collection record (needs loaded flags +0x7c/+0x7d), default from 14aaeb6ec. Script stores it into ped-creation data beside _GET_PERSCHAR_MODEL_NAME."
}
```
