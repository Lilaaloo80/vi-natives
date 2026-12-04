---
ns: PED
aliases: ["_CREATE_PED_BASIC"]
confidence: rage.tools exe-ghidra-consensus
---
## _CREATE_PED_OUTFIT

```c
// 0xC3A8018F37C83A00
Any _CREATE_PED_OUTFIT(Any model, Vector3 coords, float heading, BOOL flagA, BOOL flagB, BOOL flagC, Vector3 appearance, BOOL flagD, Any outfit, Any cancelToken, int typeHandle);
```

Starts creating a ped of a given model with a prepared outfit appearance at a position and heading. It is asynchronous: it returns a task whose result is the new ped, so it cannot be used from a vi-scripting script yet.

### How game scripts use it
A script helper first checks that the model is a ped model. Unless it is told to skip the step, it requests the model's outfit appearance with `_REQUEST_OUTFIT_FROM_MODEL` and waits for that task; the result holds a 12-byte appearance block that is passed to this native. It then calls this native, waits for the returned task and reads the new ped handle from the task result (offset 0x28). A zero handle means the ped was not created or the creation was cancelled.

After a successful creation the helper calls `SetEntityShouldFreezeWaitingOnCollision` on the ped (when it is active), releases the appearance with its release native, and calls `SetModelAsNoLongerNeeded` on the model.

### Arguments
The helper packs several booleans into one flag word and passes them as separate arguments: bit 2 gives the first boolean, the inverse of bit 4 the second, bit 16 the third and the inverse of bit 64 the fourth. Bit 32 skips the appearance request, bit 8 turns off the freeze-on-collision call and bit 128 skips one extra ped call. What each boolean controls is not named in the scripts.

The coordinates take three floats. The heading is a float. The appearance block is passed in the argument the signature calls `rotation`. The last two arguments are a cancellation token and the type of the task the native returns; scripts always pass the same task type.

### Why it is not callable from Lua
The native needs a script-VM task type and its result can only be read by awaiting that task. A vi-scripting script has no way to build the type or wait on the task, so a call from Lua cannot return a usable ped. For the same reason the other ped creation natives that return tasks cannot be used either.

## Parameters
* **model**: Model hash of the ped to create. Scripts check it with IsModelAPed first.
* **coords**: World position where the ped is created.
* **heading**: Heading of the new ped, in degrees.
* **flagA**: Boolean taken from bit 2 of the helper's flag word. Its effect is not named in the scripts.
* **flagB**: Boolean that is true when bit 4 of the helper's flag word is clear. Its effect is not named in the scripts.
* **flagC**: Boolean taken from bit 16 of the helper's flag word. Its effect is not named in the scripts.
* **appearance**: 12-byte outfit appearance block, as returned in the result of the outfit request for the model (zero when the helper skips the request).
* **flagD**: Boolean that is true when bit 64 of the helper's flag word is clear. Its effect is not named in the scripts.
* **outfit**: Optional outfit pointer; scripts pass null in nearly every call.
* **cancelToken**: Cancellation token of the calling task.
* **typeHandle**: Type of the task returned by the native; scripts always pass the same type.

## Return value
A task whose result, at offset 0x28, is the handle of the new ped, or zero when it could not be created.

## Research
```json
{
 "rva": "0x04BC8DC0",
 "calls": 3,
 "arg_cells": 13,
 "return_cells": 1,
 "evidence": "(model, pos, heading, b x3, rot, b, ptr, token, type) -> Task<Handle>: ped create core FUN_14115b2f0 with 4th arg 1; native.cs wrappers call it after awaiting _REQUEST_OUTFIT_FROM_MODEL | blind second reading: _CREATE_PED_WITH_OUTFIT_FOR_ENTITY"
}
```
