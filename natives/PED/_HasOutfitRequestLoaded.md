---
ns: PED
confidence: rage.tools estimate low
---
## _HAS_OUTFIT_REQUEST_LOADED

```c
// 0xFCB8DFE9665755DB
BOOL _HAS_OUTFIT_REQUEST_LOADED(Any* requestHandleLow, int requestHandleHigh);
```

Tells whether an outfit (ped appearance) request, identified by its request handle, has finished loading.

### Handle

The request handle is a 12-byte typed reference passed by value, which the script runtime splits into two cells: `requestHandleLow` (the 8-byte id) and `requestHandleHigh` (the remaining 4 bytes, whose byte at offset 2 holds the handle type, 0 to 4). The handler rebuilds the reference, looks it up in a hashed map of outfit requests under the native lock, and returns true when the request is loaded.

### Typical use

Scripts ask for an appearance with `_REQUEST_OUTFIT_FROM_PED` (or one of the other `_REQUEST_OUTFIT_*` natives), which returns an asynchronous task. When the task is complete, its result holds the 12-byte request handle, which the script stores. It then checks `_IS_META_PED_VARIATION_REQUEST_VALID` and `_HAS_OUTFIT_REQUEST_LOADED` on the stored handle every frame and only continues, for example by applying the outfit to a ped, once both are true.

A vi-scripting script cannot wait for the asynchronous request task yet, so it has no real handle to pass.

### Behaviour with an empty handle

A handle made of zeros is never loaded: the native returns false.

## Parameters
* **requestHandleLow**: First cell of the outfit request handle: its 8-byte id.
* **requestHandleHigh**: Second cell of the outfit request handle: the remaining 4 bytes, including the handle type.

## Return value
true if the outfit request behind the handle is loaded, false if it is still loading or the handle is empty.

## Research
```json
{
 "rva": "0x03E89020",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 1,
 "estimate": "PED::_HAS_OUTFIT_REQUEST_LOADED",
 "estimate_confidence": "low",
 "estimate_evidence": "Normalises a 12-byte typed reference (type nibble 0..4) and looks the (dword,dword) pair up in a hashed map under lock 0x147895a98, next to the outfit collection lock; scripts gate on it for two stored requests before continuing."
}
```
