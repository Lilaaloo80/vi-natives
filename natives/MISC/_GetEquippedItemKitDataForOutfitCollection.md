---
ns: MISC
aliases: ["_GET_ENTRIES_OF_KIT_COLLECTION", "_GET_ENTRIES_OF_OUTFIT_COLLECTION"]
confidence: rage.tools iter2-medium
---
## _GET_EQUIPPED_ITEM_KIT_DATA_FOR_OUTFIT_COLLECTION

```c
// 0xF58B6C49DED21EFB
BOOL _GET_EQUIPPED_ITEM_KIT_DATA_FOR_OUTFIT_COLLECTION(int outfitCollection, Any* entries);
```

Fills a script array of kit entries (kit, state, category and a value) from an outfit collection whose kits have been loaded, and returns true when the collection has entries. Returns false and writes nothing for a collection that was not loaded.

### Arguments

The first argument is the handle of an outfit collection (from `RequestOutfitCollection` or an outfit handle of a persistent character). The second is where the array of entries goes: the native allocates a script array (or reuses the one it is given when it is large enough) of 16-byte `ItemKitData` elements, four 32-bit values each, the same layout as the array `GetEquippedItemKitDataForPed` returns.

### The collection must be loaded first

The entries come from the collection's loaded kit table, which `FetchOutfitCollectionKitsAsync` fills. Game scripts always await that task and check their cancellation token before calling this native. Called on a collection that was never loaded, it returns false and leaves the output array empty. That was seen with a fresh collection after `CopyAppearanceOfPedToOutfitCollection` and `CopyPedOutfitToCollection`, and with the active outfit collections of both playable characters (`GetElementsOfOutfit` listed three items for the same collection that this native rejected).

A vi-scripting script cannot await that task, so a loaded collection is not reachable from Lua and the success path has not been observed in the game.

### Use in game scripts

A script copies the player's appearance into a new collection, awaits the fetch, then calls this native with the collection handle and a new empty array, and keeps the array only when the result is true.

## Parameters
* **outfitCollection**: Handle of the outfit collection, as returned by `RequestOutfitCollection`. The collection's kits must already be loaded.
* **entries**: Where the array of `ItemKitData` entries is written. Scripts pass a new empty array.

## Return value
True when the collection holds loaded entries and the array was filled, false otherwise.

## Research
```json
{
 "rva": "0x03E854E0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Resolves id via the outfit-collection lookup shared with _RELEASE_OUTFIT_COLLECTION (loaded flags +0x7c/+0x7d), fills a ItemKitData[] (class 0x6DDABCF4A2420781) like its ped twin _GET_EQUIPPED_ITEM_KIT_DATA_FOR_PED, sorts just before it."
}
```
