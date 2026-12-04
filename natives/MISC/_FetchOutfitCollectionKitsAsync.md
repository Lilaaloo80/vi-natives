---
ns: MISC
confidence: rage.tools estimate low
---
## _FETCH_OUTFIT_COLLECTION_KITS_ASYNC

```c
// 0x7CB2C44217AD78A0
Any _FETCH_OUTFIT_COLLECTION_KITS_ASYNC(int collection, Any cancellationToken, int taskType);
```

Starts an asynchronous task that loads the kits referenced by an outfit collection, and returns the task handle that a script awaits. Once the task completes, the collection's kit table can be read and the collection can be added to a ped.

### Usage in game scripts

Scripts build a collection (`_REQUEST_OUTFIT_COLLECTION`, then fill or update it), await this native, and then either read the loaded kits with `_GET_ENTRIES_OF_OUTFIT_COLLECTION` or call `_ADD_INVENTORY_ITEM_TO_PED(ped, collection, ...)`. The collection is released with `_RELEASE_OUTFIT_COLLECTION` afterwards. After the await, scripts check the cancellation token before trusting the result.

### Invalid handle

A collection handle of -1 is rejected and the native returns a task without touching any collection.

### Calling it from vi-scripting

The last argument is the runtime type handle of `Task<DynamicOutfitHandle>`, a value that only exists in the script that compiled it, and a vi-scripting script has no way to await the returned task. It has not been called from a script, because a wrong type handle can fault inside the game.

## Parameters
* **collection**: Handle of the outfit collection whose kits are loaded, as returned by `_REQUEST_OUTFIT_COLLECTION`. -1 is rejected.
* **cancellationToken**: Cancellation token of the calling async script; scripts test it after the await to know whether the work was abandoned.
* **taskType**: Runtime type handle of `Task<DynamicOutfitHandle>`, which tells the game what kind of task to create.

## Return value
Handle of the asynchronous task. Scripts await it.

## Research
```json
{
 "rva": "0x03E840E0",
 "calls": 9,
 "arg_cells": 3,
 "return_cells": 1,
 "estimate": "MISC::_FETCH_OUTFIT_COLLECTION_KITS_ASYNC",
 "estimate_confidence": "low",
 "estimate_evidence": "int16 outfit-collection handle (-1 rejected), cancellation token and task type handle; builds an async task over the collection's kit table. Scripts await it after _REQUEST_OUTFIT_COLLECTION/_UPDATE_OUTFIT_COLLECTION_ITEM, before _ADD_INVENTORY_ITEM_TO_PED."
}
```
