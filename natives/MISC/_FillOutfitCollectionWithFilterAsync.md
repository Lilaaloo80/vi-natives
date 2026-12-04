---
ns: MISC
aliases: ["_0xA490361132B4E30A"]
confidence: rage.tools estimate low
---
## _FILL_OUTFIT_COLLECTION_WITH_FILTER_ASYNC

```c
// 0xA490361132B4E30A
Any _FILL_OUTFIT_COLLECTION_WITH_FILTER_ASYNC(int collection, Any sourceOutfits, Any appearances, BOOL flag, Any cancellationToken, int taskType);
```

Starts an asynchronous task that fills an outfit collection with the items of a list of source outfits, registering a list of appearance handles on the collection, and returns the task that a script awaits. It is the variant of the three-array fill with a single appearance array.

### Usage in game scripts

A script creates an empty destination collection with `_REQUEST_OUTFIT_COLLECTION`, builds an array of `DynamicOutfitHandle` values (usually a persistent-character outfit handle and a second collection, or a single outfit), awaits this native, releases the source collection and then adds the destination to a ped with `_ADD_INVENTORY_ITEM_TO_PED`. When the awaited task result is -1 the fill failed and the script releases the destination; otherwise the destination collection is the result to use.

### Arrays

The source array lists the outfits or collections whose items are copied. A source that is the destination itself is skipped. The appearance array holds 12-byte `CharacterAppearanceHandle` values: in 6 of the 7 calls it is empty, in the other one it holds a single appearance read from the calling script's own data. The handler stores each appearance on the destination collection and skips duplicates.

### Boolean

The boolean is 0 in most calls and otherwise comes from a per-outfit field. It is passed down to the copy and only changes how the items of the sources after the first one are added; its visible effect has not been observed.

### Invalid handle

A collection handle of -1 is rejected before anything is copied.

### Calling it from vi-scripting

The last argument is the runtime type handle of `Task<DynamicOutfitHandle>`, which is looked up in the table of the script that compiled it and does not exist in a vi-scripting script; a vi-scripting script cannot await the returned task either. The native has not been called from a script, because a wrong type handle can fault inside the game. To put items in a collection from a script, use the synchronous `_INSERT_OUTFIT_COLLECTION_ITEM`.

## Parameters
* **collection**: Handle of the destination outfit collection, as returned by `_REQUEST_OUTFIT_COLLECTION`. -1 is rejected.
* **sourceOutfits**: Script array of `DynamicOutfitHandle` values: the outfits or collections whose items are copied into the destination.
* **appearances**: Script array of `CharacterAppearanceHandle` values (12 bytes each) stored on the destination collection; usually empty.
* **flag**: Boolean option passed through to the copy of the source items; scripts pass 0 in most calls.
* **cancellationToken**: Cancellation token of the calling async script; scripts test it after the await to know whether the work was abandoned.
* **taskType**: Runtime type handle of `Task<DynamicOutfitHandle>`, which tells the game what kind of task to create.

## Return value
The task that the script awaits. Its result is -1 when the fill failed.

## Research
```json
{
 "rva": "0x03E841C0",
 "calls": 7,
 "arg_cells": 6,
 "return_cells": 1,
 "estimate": "MISC::_FILL_OUTFIT_COLLECTION_WITH_FILTER_ASYNC",
 "estimate_confidence": "low",
 "estimate_evidence": "(collection from _REQUEST_OUTFIT_COLLECTION, item hash array, one filter array, bool, token, task type) -> awaited Task; sibling of 28C0 with one filter array; heist/finale scripts then _ADD_INVENTORY_ITEM_TO_PED and release the collections."
}
```
