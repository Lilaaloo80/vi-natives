---
ns: MISC
confidence: rage.tools exe-behaviour-medium
---
## _REQUEST_OUTFIT_FROM_MODEL

```c
// 0xF5232E6708E87849
Any _REQUEST_OUTFIT_FROM_MODEL(Any modelHash, int outfitHash, Any cancellationToken, int taskType);
```

Starts an asynchronous request for one of a ped model's outfits, chosen by outfit hash, and returns the game task that will hold the resulting appearance handle.

### Behavior (read from the game's code, not called in the game)

The native returns a task object, not the handle itself. When the task completes, a 12-byte appearance handle is stored in it at offset `0x28`; the first 4 bytes are the request id and are 0 when the request failed.

The handler fetches the outfit list the game holds for the model (an array of 32-byte entries, each starting with the outfit hash) and looks for `outfitHash` in it. If the model has no list or the hash is not in it, it returns a task that is already completed with an empty handle. Otherwise it builds the 12-byte request key from the model and the outfit hash (the same key `_REQUEST_OUTFIT_FROM_PED` builds for a ped of that model) and queues the request.

### How scripts use it

- Scripts call it only after `IS_MODEL_A_PED(model)` is true.
- The result is passed to the ped-creation routines as the outfit to dress the new ped with; afterwards, a handle whose id is not 0 and that is still valid is freed with `_RELEASE_REQUEST_HANDLE`.
- One caller reads the model from an item's data and the outfit hash from the item's tint index, using `0x31979DC0` when the index is 0. The same value is the default outfit hash of `_REQUEST_OUTFIT_FROM_PED`.
- The cancellation token is passed as 0 by most callers.
- A caller checks the task's `IsCompleted` right after the call and only suspends when it is not completed, so requests for already loaded outfits finish immediately.

### Calling it from a vi-scripting script

The last argument is the game's type handle for the task type (`Task<CharacterAppearanceHandle>`), which a Lua script cannot obtain. A wrong value reaches the task allocator while the global native lock is held, so a fault would freeze the game; for that reason the native was not called. Even with a valid type handle, a Lua script cannot await the returned task.

### Uncertain

Which outfit hashes each model holds was not listed.

## Parameters
* **modelHash**: Hash of a ped model; scripts check it with `IS_MODEL_A_PED` first.
* **outfitHash**: Hash of one of the outfits the model holds; scripts pass an item's tint index, or `0x31979DC0` when it is 0. A hash the model lacks gives an empty handle.
* **cancellationToken**: The script's cancellation token, passed by value; scripts mostly pass 0.
* **taskType**: The game's type handle for the `Task<CharacterAppearanceHandle>` task type; scripts pass it as a compile-time constant.

## Return value
A pointer to the game task for the request. The 12-byte appearance handle is stored in it at offset 0x28 once it completes; its first 4 bytes are 0 when the request failed.

## Research
```json
{
 "rva": "0x03E8F5E0",
 "calls": 5,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "(model hash, outfit hash, cancel token, caller line) -> Task: 140fb4c70(model) gives the model's outfit list (0x20-byte entries), the hash must be in it, key from 1427946f0(model, hash) (the key _REQUEST_OUTFIT_FROM_PED builds), queued by 143e987a0; native.cs calls it only when IS_MODEL_A_PED(model); sorts between FOR_PED_FROM_KIT and FROM_PED"
}
```
