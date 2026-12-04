---
ns: PAD
aliases: ["_ADD_GAMEPLAY_PRESET_REQUEST_THIS_FRAME"]
confidence: verified-medium
---
## _ADD_CONTROL_REQUEST_THIS_FRAME

```c
// 0x57C08508BA6108A5
int _ADD_CONTROL_REQUEST_THIS_FRAME(Hash presetHash, int layer);
```

Requests a gameplay input preset (for example one that disables an input action) for the current frame only, and returns a request handle. Call it every frame for as long as the preset must stay active.

### Behaviour

Same lookup as `_ADD_CONTROL_REQUEST`, but the request is not kept: while it was called every frame, `_GET_INPUT_LAYER_PRESET` on the target layer returned the preset hash after each frame; two frames after the last call it returned 0. There is nothing to delete. Scripts call it every tick (for example `DisableVehicleExit`, with layer 0, in 127 sites).

### Layer

Pass 0 to use the preset's own default layer (`DisableCrouch` went to layer handle `0x1202`), or a handle from `_GET_GAMEPLAY_PRESET_LAYER`. `0x250A2665` on the `GameMode` layer was accepted. As with the persistent variant, a preset not allowed in the given layer is refused (result 0; only seen with the persistent variant, shared code path).

### Return value

The same 32-bit handle as `_ADD_CONTROL_REQUEST`: low 16 bits = layer handle, high 16 bits = counter (it increased by one per call, 0x28 after about 40 frames). Scripts nearly always discard it.

### Uncertain

That the preset really blocks the game's input was not observed; only the layer's preset hash was read back. The meaning of most preset hashes (`0xA1D3A97D`, `0x485FFBBE`...) is unknown. Whether a one-frame request can be turned off early with `_DEACTIVATE_CONTROL_REQUEST` was not tested.

## Parameters
* **presetHash**: Hash of the gameplay input preset to request, such as the hash of DisableCrouch or DisableVehicleExit. A string is hashed with joaat.
* **layer**: Layer handle from _GET_GAMEPLAY_PRESET_LAYER, or 0 to use the preset's own default layer.

## Return value
A request handle (low 16 bits = layer handle, high 16 bits = counter), or 0 when the request was refused. Usually ignored.

## Examples
Disable crouching for 1.5 seconds

```lua
local endTime = GetGameTimer() + 1500
local request
while GetGameTimer() < endTime do
    request = AddControlRequestThisFrame('DisableCrouch', 0)
    Wait(0)
end
```

## Research
```json
{
 "rva": "0x04BC60C0",
 "calls": 2317,
 "arg_cells": 2,
 "return_cells": 1,
 "estimate": "PAD::_ADD_CONTROL_REQUEST_THIS_FRAME",
 "estimate_confidence": "low",
 "estimate_evidence": "FUN_1419cfa60(out,1,hash,type 0,layer) under the input registry lock 0x14ab77b98 adds an input preset request; same path as 0xFCF5 with type 0; 2317 calls, result never kept, so read as the per-frame variant"
}
```
