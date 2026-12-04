---
ns: MISC
confidence: rage.tools exe-behaviour-medium
---
## _REQUEST_OUTFIT_FOR_BODY_TYPE_FROM_KIT

```c
// 0x3917CCB414B4228D
Any _REQUEST_OUTFIT_FOR_BODY_TYPE_FROM_KIT(int bodyType, int kit, int kitState, BOOL flag, Any cancellationToken, int taskType);
```

Starts an asynchronous request for the appearance made by one clothing kit in one kit state for a given body type (0 or 1), without needing a ped, and returns the game task that will hold the resulting appearance handle.

### Behavior (read from the game's code, not called in the game)

The native returns a task object, not the handle itself. When the task completes, a 12-byte appearance handle is stored in it at offset `0x28`; the first 4 bytes are the request id and are 0 when the request failed.

The handler accepts only body types 0 and 1: any other value gives a task that is already completed with an empty handle. It looks the kit up in the kit table of that body type, then the kit state in the kit's entries (a state missing from the kit falls back to the parent kit's); a failed lookup also gives an already completed empty task. It then builds the same 12-byte request key as `_REQUEST_OUTFIT_FOR_PED_FROM_KIT`; when `flag` is true, the byte at offset `0xA` of the key is set to `0xF` before queuing. The request is queued in the global request map under a lock. Unlike the ped variant, nothing is appended from an existing ped, so the result depends only on the body type, kit and state.

### How scripts use it

- It is the fallback of `_REQUEST_OUTFIT_FOR_PED_FROM_KIT`: when that request returns an empty handle, scripts repeat the request with the same kit and state and a body type of 0, with `flag` false.
- A wrapper returns an already completed empty handle without calling the native when the kit is 0 or the cancellation token is already cancelled.
- The resulting handle is passed to `_APPLY_INVENTORY_ITEM_TO_PED` and freed with `_RELEASE_REQUEST_HANDLE`.
- Which body type is 0 and which is 1 was not established; scripts pass 0 in every call that was read.

### Calling it from a vi-scripting script

The last argument is the game's type handle for the task type (`Task<CharacterAppearanceHandle>`), which a Lua script cannot obtain. A wrong value reaches the task allocator while the global native lock is held, so a fault would freeze the game; for that reason the native was not called. Even with a valid type handle, a Lua script cannot await the returned task.

### Uncertain

The purpose of `flag` (the `0xF` written into the key) was not followed. The 8-byte cancellation token is passed by value.

## Parameters
* **bodyType**: Body type to resolve the kit for. Only 0 and 1 are accepted; any other value gives an empty handle. Scripts pass 0.
* **kit**: Hash of the clothing kit to request. 0 gives an empty handle.
* **kitState**: Hash of the kit state to request; scripts pass `Hash("base")`. A state the kit lacks falls back to its parent kit.
* **flag**: When true, byte 0xA of the request key is set to 0xF before the request is queued. Scripts pass false; the effect was not followed.
* **cancellationToken**: The script's cancellation token, passed by value.
* **taskType**: The game's type handle for the `Task<CharacterAppearanceHandle>` task type; scripts pass it as a compile-time constant.

## Return value
A pointer to the game task for the request. The 12-byte appearance handle is stored in it at offset 0x28 once it completes; its first 4 bytes are 0 when the request failed.

## Research
```json
{
 "rva": "0x03E8F500",
 "calls": 3,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "(body 0/1, kit hash, kit item hash, bool, cancel token, caller line) -> Task: body < 2, kit from the kit table DAT_14ab566c0 (140065fb0), item from its 0xb8-byte entries with parent fallback (143e479e0), key 141a67930, bool sets key byte +0xa = 0xf, queued under lock 0x1498f77a8 in map 0x1498f77e8 like _REQUEST_OUTFIT_FROM_PED; native.cs falls back to it after 0xAAB1 with the same (f_28, f_2C) and"
}
```
