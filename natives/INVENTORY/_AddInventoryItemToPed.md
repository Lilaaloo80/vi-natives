---
ns: INVENTORY
confidence: rage.tools exe-behaviour-medium
---
## _ADD_INVENTORY_ITEM_TO_PED

```c
// 0xCB938A84ADA7AA53
Any _ADD_INVENTORY_ITEM_TO_PED(Ped ped, int outfitCollection, Any cancellationToken, int taskType);
```

Starts applying a filled outfit collection to a ped and returns the task that completes once the ped's look is refreshed. Scripts await the task.

### Behaviour

The native is asynchronous: it returns a task (typed `Task<DynamicOutfitHandle>` in the scripts) that a script awaits. It rejects a collection id whose low 16 bits are 0xFFFF and a ped that does not resolve; in those cases it returns an already completed task of the requested type. Otherwise it registers a request with a new request id, applies the collection to the ped if the collection is filled and loaded, and refreshes the ped's components. If the collection is not ready, the failure path of the cancellation token is called and the application does not happen.

### Typical sequence in scripts

1. `_REQUEST_OUTFIT_COLLECTION()` creates a collection.
2. An asynchronous fill (`_FILL_OUTFIT_COLLECTION_ASYNC`) loads the dynamic outfits and appearances into it.
3. `_ADD_INVENTORY_ITEM_TO_PED(ped, collection, cancellationToken, taskType)` applies it, awaited.
4. `_RELEASE_OUTFIT_COLLECTION(collection)` frees the collection.

For Jason and Lucia, scripts then store the result with `_SET_ACTIVE_PERSCHAR_OUTFIT_HASH`.

### Limits

The last two arguments belong to the scripts' task machinery (a cancellation token and the type handle of the task). A vi-scripting script has neither, so the native cannot be called from Lua in a meaningful way.

## Parameters
* **ped**: The ped that receives the outfit. Scripts pass the player's ped, a persistent character's ped or a mission ped.
* **outfitCollection**: Handle of a filled outfit collection from `_REQUEST_OUTFIT_COLLECTION`: low 16 bits are the pool index, high 16 bits a generation. -1 is rejected.
* **cancellationToken**: The scripts' cancellation token for the awaiting task (0 in some calls).
* **taskType**: Type handle of the awaited task, `Task<DynamicOutfitHandle>` in the scripts.

## Return value
The task a script awaits; it completes when the ped's look has been refreshed.

## Research
```json
{
 "rva": "0x03E829C0",
 "calls": 28,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "(CPed, item id (short, -1 rejected), int64, int) -> int64: FUN_143eb9110 resolves the ped, allocates a request id DAT_146c69948, FUN_141c17700 + FUN_1427782f0(ped, item) and refreshes the ped component (FUN_145ebef80); the last arg is a source line (38325, 32386, ...); scripts call it near _INVENTORY_GET_INVENTORY_ID_FROM_PED; in the run that ends at ARE_WITNESSES_ACTIVE"
}
```
