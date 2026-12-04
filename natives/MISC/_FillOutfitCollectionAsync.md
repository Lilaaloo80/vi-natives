---
ns: MISC
confidence: rage.tools estimate low
---
## _FILL_OUTFIT_COLLECTION_ASYNC

```c
// 0x28C06A9D385C0DAE
Any _FILL_OUTFIT_COLLECTION_ASYNC(int collection, Any sourceOutfits, Any appearancesA, Any appearancesB, BOOL flag, Any cancellationToken, int taskType);
```

Starts an asynchronous task that fills an outfit collection from a list of source outfits, and returns the task handle that a script awaits. Scripts use it to build a new collection from a persistent outfit plus an existing collection before adding it to a ped.

### Usage in game scripts

A script creates an empty collection with `_REQUEST_OUTFIT_COLLECTION`, builds an array of two outfit handles (a collection handle and a persistent-character outfit handle from `_GET_HANDLE_OF_PERSCHAR_OUTFIT`, or a collection and an outfit hash), awaits this native, releases the source collection, and then reads the result with `_GET_ELEMENTS_OF_OUTFIT` (an empty result means the fill failed and the collection is released). Some callers instead pass the filled collection to `_ADD_INVENTORY_ITEM_TO_PED`.

### Arrays

The two appearance arrays are empty in 20 of the 22 calls; the other calls pass appearance handle arrays built next to the two outfit handles. The boolean is true in most calls and otherwise comes from a per-outfit field, and its exact effect is not established.

### Invalid handle

A collection handle of -1 is rejected before anything is copied.

### Calling it from vi-scripting

The last argument is the runtime type handle of `Task<DynamicOutfitHandle>`, which only exists in the script that compiled it, and a vi-scripting script cannot await the returned task. It has not been called from a script, because a wrong type handle can fault inside the game. The synchronous `_INSERT_OUTFIT_COLLECTION_ITEM` is the usable way to put items in a collection.

## Parameters
* **collection**: Handle of the destination outfit collection, as returned by `_REQUEST_OUTFIT_COLLECTION`. -1 is rejected.
* **sourceOutfits**: Script array of `DynamicOutfitHandle` values: the outfits or collections whose items are copied into the destination.
* **appearancesA**: Script array of `CharacterAppearanceHandle` values (12 bytes each); usually empty.
* **appearancesB**: Second script array of `CharacterAppearanceHandle` values (12 bytes each); usually empty.
* **flag**: Boolean option passed through to the fill task; scripts pass true in most calls and a per-outfit field in the others.
* **cancellationToken**: Cancellation token of the calling async script; scripts test it after the await to know whether the work was abandoned.
* **taskType**: Runtime type handle of `Task<DynamicOutfitHandle>`, which tells the game what kind of task to create.

## Return value
Handle of the asynchronous task. Scripts await it.

## Research
```json
{
 "rva": "0x03E84140",
 "calls": 16,
 "arg_cells": 7,
 "return_cells": 1,
 "estimate": "MISC::_FILL_OUTFIT_COLLECTION_ASYNC",
 "estimate_confidence": "low",
 "estimate_evidence": "(collection handle, array of item hashes, two arrays of type_DBE8A30D filters, bool, token, task type) -> awaited Task; same core as A490 with one more filter array; scripts then _ADD_INVENTORY_ITEM_TO_PED with the collection."
}
```
