---
ns: MISC
confidence: rage.tools exe-behaviour-medium
---
## _REQUEST_OUTFIT_FROM_PED

```c
// 0x0D705C30D6E46F42
Any _REQUEST_OUTFIT_FROM_PED(Ped ped, int outfitHash, Any cancellationToken, int taskType);
```

Asks the game to load a ped's outfit, given by its outfit hash, and returns a task that completes with a 12-byte appearance handle for it.

### Behaviour (read from the game's code, not run in the game)

The handler resolves the ped to its engine object, builds an outfit key from the ped's model and the outfit hash, adds the ped's appearance layers to it and queues the request. The request is a task: the native returns at once and the task completes when the appearance is loaded. Game scripts `await` it and store the result, a 12-byte appearance handle: two dwords, a byte and a type byte. The handle sits at offset 0x28 of the task object.

When the ped is the null entity or does not resolve, the native returns a task that is already finished with an empty handle (its first dword is 0). Scripts test that dword before using the handle.

Scripts use the handle like this: they check it with `_IS_META_PED_VARIATION_REQUEST_VALID`, wait for `_HAS_OUTFIT_REQUEST_LOADED`, apply it with `_APPLY_INVENTORY_ITEM_TO_PED` and give it back with `_RELEASE_REQUEST_HANDLE`. They apply it to non-player peds only: the helper that applies it skips Jason and Lucia.

### The outfit hash

Scripts pass a fixed outfit hash per ped (for example 0x218A6646 or 0xFDA6A632) and substitute 0x31979DC0 when it is 0. What those hashes name was not established.

### Calling it from a vi-scripting script

The fourth argument is the script's own type id for `Task<CharacterAppearanceHandle>`: the game resolves it in the type table of the script that makes the call and builds the task from it. A vi-scripting script has no such id and cannot wait for the task, so this native was not run in the game: a made-up id risks a fault inside the game.

### Related natives

`_REQUEST_OUTFIT_FOR_PED_FROM_KIT` asks for a kit instead of an outfit hash, `_REQUEST_OUTFIT_HASH_FOR_BODY_TYPE` and `_REQUEST_OUTFIT_NAMED` request an outfit without a ped.

## Parameters
* **ped**: The ped whose outfit is requested. The null entity or an entity that is not a ped gives an already finished task with an empty handle.
* **outfitHash**: Hash of the outfit to request. Scripts pass 0x31979DC0 when they have no specific outfit.
* **cancellationToken**: Cancellation token of the calling script's async code. Scripts pass 0 in most calls.
* **taskType**: The calling script's type id for the result task (`Task<CharacterAppearanceHandle>`). The game builds the returned task from it.

## Return value
A task that completes with the 12-byte appearance handle of the requested outfit (first dword 0 when nothing could be requested).

## Research
```json
{
 "rva": "0x03E8F640",
 "calls": 18,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "(ped, outfit hash default 0x31979DC0, cancel token, caller line) -> Task: FUN_143e986c0 resolves CPed, builds a 12-byte outfit key FUN_1427946f0(model +0x20/+0x60, hash), appends the appearance component 7 layers (FUN_1450a16e0 +0x154/+0x300 via FUN_143997e50), then FUN_143e987a0 queues it under lock 0x1498f77a8 / map 0x1498f77c8 (beside the outfit handle sentinel DAT_1498f7828) and returns a Task"
}
```
