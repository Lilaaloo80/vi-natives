---
ns: MISC
confidence: rage.tools exe-behaviour-medium
---
## _REQUEST_OUTFIT_FOR_PED_FROM_KIT

```c
// 0xAAB1DA038E5C18C0
Any _REQUEST_OUTFIT_FOR_PED_FROM_KIT(Ped ped, int kit, int kitState, Any cancellationToken, int taskType);
```

Starts an asynchronous request for the appearance made by one clothing kit in one kit state (for example `base`), resolved against the body type of the given ped, and returns the game task that will hold the resulting appearance handle.

### Behavior (read from the game's code, not called in the game)

The native returns a task object, not the handle itself. When the task completes, a 12-byte appearance handle is stored in it at offset `0x28`; the first 4 bytes are the request id and are 0 when the request failed. Scripts await the task, read the handle, and fail over to `_REQUEST_OUTFIT_FOR_BODY_TYPE_FROM_KIT` when the id is 0.

The handler resolves the ped to its entity, derives the body type from the ped's model, looks the kit up in the kit table of that body type, then looks the kit state up in the kit's entries (a state missing from the kit falls back to the parent kit's). If any lookup fails, a task that is already completed with an empty handle is returned. Otherwise it builds a 12-byte request key from the kit, the state and the body type, appends the layers the ped is already wearing (the same step `_REQUEST_OUTFIT_FROM_PED` performs), and queues the request in a global map under a lock. The returned task finishes once the game has loaded the assets of the request.

### How scripts use the handle

- The handle is passed to `_APPLY_INVENTORY_ITEM_TO_PED` (ped, handle, flag) to dress the ped, then freed with `_RELEASE_REQUEST_HANDLE`.
- `_HAS_OUTFIT_REQUEST_LOADED` and `_IS_META_PED_VARIATION_REQUEST_VALID` tell whether a handle is loaded and valid.
- Scripts never call it for the two player characters (Jason and Lucia): they skip the request and return, so it is meant for other peds.
- Typical arguments: kit `0xF55FA026` with state `Hash("base")`, or a kit hash read from item data with `base` or `raised`.

### Calling it from a vi-scripting script

The last argument is the game's type handle for the task type (`Task<CharacterAppearanceHandle>`), which a Lua script cannot obtain. A wrong value reaches the task allocator while the global native lock is held, so a fault would freeze the game; for that reason the native was not called. Even with a valid type handle, a Lua script cannot await the returned task.

### Uncertain

What the cancellation token (one 8-byte value, 0 when unused) does after the request is queued was not followed. The kit and state values accepted are only those present in the game's kit data.

## Parameters
* **ped**: The ped the appearance is requested for. Its model decides which body type, and therefore which kit entries, are used. Scripts never pass the player characters.
* **kit**: Hash of the clothing kit to request (for example `0xF55FA026`).
* **kitState**: Hash of the kit state to request; scripts pass `Hash("base")` or `Hash("raised")`. A state the kit lacks falls back to its parent kit.
* **cancellationToken**: The script's cancellation token, passed by value; scripts pass the token of the running task.
* **taskType**: The game's type handle for the `Task<CharacterAppearanceHandle>` task type; scripts pass it as a compile-time constant.

## Return value
A pointer to the game task for the request. The 12-byte appearance handle is stored in it at offset 0x28 once it completes; its first 4 bytes are 0 when the request failed.

## Research
```json
{
 "rva": "0x03E8F570",
 "calls": 2,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "(ped, kit hash, kit item hash, cancel token, caller line) -> Task: resolves CPed, body type from model +0x60 (142799490), the same kit lookups and key as 0x3917, appends the ped's appearance layers (1450a16e0 +0x154/+0x300 via 143997e50) as _REQUEST_OUTFIT_FROM_PED does, map 0x1498f77e8; native.cs uses it unless the ped is player_jason or player_lucia"
}
```
