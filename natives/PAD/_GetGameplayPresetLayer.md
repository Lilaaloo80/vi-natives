---
ns: PAD
confidence: verified-medium
---
## _GET_GAMEPLAY_PRESET_LAYER

```c
// 0xBB1B5FAE4489DB07
int _GET_GAMEPLAY_PRESET_LAYER(Hash layerHash);
```

Looks up an input layer by its name hash and returns the layer's handle, which the gameplay preset request natives take as their layer argument. Returns 0 when no layer has that hash.

### Return value

A 16-bit handle in the low half of the result: byte 0 is 2 for every layer observed, byte 1 is the layer's slot in the game's input registry (`GameMode` = slot 30, `CUTSCENE` = 29, `minigame` = 23, `walkandtalk` = 22, hash `0x1CE04F7F` = 18, hash `0x430FF8C8` = 24). The same hash always returns the same handle. Scripts keep the handle in a 2-byte struct and pass it as the `layer` argument of `_ADD_CONTROL_REQUEST` and `_ADD_CONTROL_REQUEST_THIS_FRAME`, and to `_GET_INPUT_LAYER_PRESET` (which returned the preset hash of the layer).

### Code path

The handler takes the native lock and only does a lookup by hash in the input layer registry (no script thread access); it writes 0 when no entry matches (read from the disassembly, the not-found case was not run).

### Not tested

A hash that is not a layer was not passed. A previous run of seven consecutive calls including an unknown layer name and 0 ended with the game no longer ticking; the cause was not established, so avoid unknown hashes. The names of the layers are the ones scripts pass (`Hash("GameMode")` etc.).

## Parameters
* **layerHash**: Name hash of the input layer, such as the hash of GameMode, CUTSCENE, minigame or walkandtalk. A string is hashed with joaat.

## Return value
The layer handle (byte 0 = 2 in every case seen, byte 1 = slot in the layer registry), or 0 when no layer has that hash.

## Examples
Find the GameMode input layer

```lua
local layer = GetGameplayPresetLayer('GameMode')
local layerId = layer & 0xFF
local layerSlot = (layer >> 8) & 0xFF
print(('GameMode layer: id %d, slot %d'):format(layerId, layerSlot))
```

## Research
```json
{
 "rva": "0x04BCADB0",
 "calls": 107,
 "arg_cells": 1,
 "return_cells": 1,
 "estimate": "PAD::_GET_GAMEPLAY_PRESET_LAYER",
 "estimate_confidence": "low",
 "estimate_evidence": "under lock, FUN_1441caa40 looks the hash up in registry DAT_14ab77b90 and returns its 2-byte (id,slot) handle; scripts pass 'GameMode' etc. and feed the result to 0xFCF521ABE199E7EF(hash, 2, layer)"
}
```
