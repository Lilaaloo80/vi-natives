---
ns: MISC
confidence: rage.tools exe-behaviour-medium
---
## _REQUEST_OUTFIT_HASH_FOR_BODY_TYPE

```c
// 0xAC4EF8F92E5C040C
Any _REQUEST_OUTFIT_HASH_FOR_BODY_TYPE(int bodyType, int outfitHash, BOOL flag, Any cancellationToken, int taskType);
```

Asks the game to load an outfit by its hash for a body type (0 or 1) instead of for a given ped, and returns a task that completes with a 12-byte appearance handle.

### Behaviour (read from the game's code, not run in the game)

The handler looks the outfit hash up in the game's outfit table for the given body type, builds the outfit key and queues the request. Like `_REQUEST_OUTFIT_FROM_PED` it returns a task, which game scripts `await`; the result is a 12-byte appearance handle (two dwords, a byte and a type byte), at offset 0x28 of the task object.

The body type must be 0 or 1: any other value, an unknown outfit hash or a hash of 0 gives a task that is already finished with an empty handle (its first dword is 0). The boolean sets a flag byte of the key to 0xF; what that flag selects was not established.

Scripts reach it through a helper that returns an empty finished task at once when the outfit hash is 0 or when its cancellation token is already cancelled, and otherwise calls the native with body type 0. They then check the first dword of the handle, store the handle and apply or release it later (`_APPLY_INVENTORY_ITEM_TO_PED`, `_RELEASE_REQUEST_HANDLE`).

### Calling it from a vi-scripting script

The last argument is the calling script's own type id for `Task<CharacterAppearanceHandle>`, which a vi-scripting script does not have and cannot wait on, so this native was not run in the game: a made-up id risks a fault inside the game.

### Related natives

`_REQUEST_OUTFIT_FROM_PED` (outfit for a ped), `_REQUEST_OUTFIT_FOR_BODY_TYPE_FROM_KIT` (the same for a kit) and `_REQUEST_OUTFIT_NAMED`.

## Parameters
* **bodyType**: Body type, 0 or 1. Scripts pass 0. Any other value gives an already finished task with an empty handle.
* **outfitHash**: Hash of the outfit to request. 0 or an unknown hash gives an empty handle.
* **flag**: Boolean that sets a flag byte (0xF) in the outfit key. Scripts pass 1 or a value they were given.
* **cancellationToken**: Cancellation token of the calling script's async code.
* **taskType**: The calling script's type id for the result task (`Task<CharacterAppearanceHandle>`).

## Return value
A task that completes with the 12-byte appearance handle of the requested outfit (first dword 0 when nothing could be requested).

## Research
```json
{
 "rva": "0x03E8F6B0",
 "calls": 3,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "(body 0/1, outfit hash, bool, cancel token, caller line) -> Task: body < 2, outfit from the outfit table DAT_14ab56730 (143e479a0 -> 143e22fc0), key 141a678a0, bool sets key byte +0xa = 0xf, queued in map 0x1498f77d8 (the kit requests use 0x1498f77e8); native.cs calls it with the same f_38/f_28 fields as 0x3917; after _REQUEST_OUTFIT_FROM_PED"
}
```
