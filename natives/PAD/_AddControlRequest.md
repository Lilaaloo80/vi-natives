---
ns: PAD
aliases: ["_ADD_GAMEPLAY_PRESET_REQUEST"]
confidence: verified-medium
---
## _ADD_CONTROL_REQUEST

```c
// 0xFCF521ABE199E7EF
int _ADD_CONTROL_REQUEST(Hash presetHash, int mode, int layer);
```

Adds a request for a named gameplay input preset (for example one that disables an input action) to an input layer and returns a handle. The preset stays active until the handle is passed to _DEACTIVATE_CONTROL_REQUEST.

### Behaviour

The preset is looked up by hash in the game's preset table; if it exists and is allowed in the target layer, a request is stored on that layer and the layer's current preset (read with `_GET_INPUT_LAYER_PRESET`) becomes the preset hash. Deleting the request makes the layer's preset return to 0.

### Layer

Pass 0 to put the request on the preset's own default layer (`DisableCrouch` went to layer handle `0x1202`), or a handle from `_GET_GAMEPLAY_PRESET_LAYER` to target a specific layer. A preset that is not allowed in the layer you pass is refused and the result is 0: `DisableCrouch` on the `GameMode` layer returned 0, while `0x250A2665` (the pair a game script uses) on `GameMode` was accepted.

### Return value

A 32-bit handle: the low 16 bits are the layer handle the request went to, the high 16 bits a counter that increases with every request added to that layer. 0 means the request was refused (unknown preset, or preset not allowed in the layer). Scripts test the low byte (`(byte)handle > 0`) before keeping the handle, and delete it later with `_DEACTIVATE_CONTROL_REQUEST(handle)`, which returned true once and false the second time.

### Uncertain

`mode` (p1) is 2 in 482 of 496 script calls, 1 in 13 and 0 in 1; only 2 was run. The code forwards it unchanged into the stored request record, and the one-frame variant `_ADD_CONTROL_REQUEST_THIS_FRAME` passes 0 there, so it probably says whether the request persists, but this was not isolated. That the preset actually blocks the game's input (for instance crouching) was not observed; only the layer's preset hash was read back. Most presets in scripts are passed as bare hashes. A request that is never deleted stays on the layer.

## Parameters
* **presetHash**: Hash of the gameplay input preset to request, such as the hash of DisableCrouch or DisableVehicleExit. A string is hashed with joaat.
* **mode**: Request mode. Scripts pass 2 almost every time (1 in a few calls); only 2 was tested.
* **layer**: Layer handle from _GET_GAMEPLAY_PRESET_LAYER, or 0 to use the preset's own default layer.

## Return value
A request handle to give to _DEACTIVATE_CONTROL_REQUEST (low 16 bits = layer handle, high 16 bits = counter), or 0 when the request was refused.

## Examples
Disable crouching for a moment

```lua
local request = AddControlRequest('DisableCrouch', 2, 0)
Wait(500)
local layer = request & 0xFFFF
local active = GetInputLayerPreset(layer)
local removed = DeactivateControlRequest(request)
```

## Research
```json
{
 "rva": "0x04BC6130",
 "calls": 526,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "input registry lock 0x14ab77b98, FUN_1441ca020 adds a preset request (e.g. \"DisableVehicleExit\", type 2) and returns a handle that scripts store and later remove with 0xB02B860C01D73770 / test with _DOES_CONTROL_REQUEST_EXIST",
 "estimate": "PAD::_ADD_GAMEPLAY_PRESET_REQUEST",
 "estimate_confidence": "low",
 "estimate_evidence": "confidence:low: (hash, int, layer) -> same FUN_1441ca020 path with the int as the layer type it must match (scripts pass 2), handle kept for 0xB02B860C01D73770; sorts after the THIS_FRAME twin by the underscore rule; words guessed"
}
```
