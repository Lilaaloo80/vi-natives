---
ns: PERSCHAR
aliases: ["SET_DISPATCH_CONFIG_DATA"]
confidence: rage.tools estimate low
---
## _SET_DIRT_PRESET_ON_OUTFIT

```c
// 0xC564DBE7301F124C
BOOL _SET_DIRT_PRESET_ON_OUTFIT(int outfitCollection, int preset, Any modelHash);
```

Looks a preset id up in a table of 11 presets for a character model and stores the resulting scale factor in an outfit collection; returns true when the preset and the model are known.

### Presets

Only these preset ids are accepted: 115, 141, 162, 167, 172, 177, 182, 187, 192, 197 and 202. Any other value, and anything above 299, returns false and leaves the collection untouched.

### Model hash

The third argument is the full 64-bit hash of the model's archetype, not the 32-bit value returned by `GetEntityModel`. For Lucia it is `0x6B13B6B43F959856`. The 32-bit value is not found and the call returns false. An unknown hash also returns false.

### Stored value

The model's archetype has a flag byte; when bit 2 of it is clear the stored float is `preset / 172`, otherwise `preset / 182` (the preset ids read like heights in centimetres, 172 and 182 being the reference heights). With Lucia (bit clear) preset 172 stored 1.000, 115 stored 0.669 and 202 stored 1.174. The second column of the table was read from the game's memory but not exercised with a model that has the bit set.

The float is written in the outfit collection's own record, and no native that reads it back has been found. No script of the game calls this native with real values, so what the game uses the stored factor for is not established.

The collection handle must come from `RequestOutfitCollection`; a handle of -1 returns false.

## Parameters
* **outfitCollection**: Handle of the outfit collection that receives the value, as returned by `RequestOutfitCollection`.
* **preset**: Preset id, one of 115, 141, 162, 167, 172, 177, 182, 187, 192, 197 or 202.
* **modelHash**: Full 64-bit hash of the character model's archetype (0x6B13B6B43F959856 for Lucia).

## Return value
True when the preset and the model were found and the value was stored, false otherwise.

## Examples
Store the reference preset for Lucia in a new outfit collection

```lua
local luciaModel = 0x6B13B6B43F959856
local outfit = RequestOutfitCollection()
if (SetDirtPresetOnOutfit(outfit, 172, luciaModel)) then
    print('preset 172 stored')
end
ReleaseOutfitCollection(outfit)
```

## Research
```json
{
 "rva": "0x03E903E0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "estimate": "PERSCHAR::_SET_DIRT_PRESET_ON_OUTFIT",
 "estimate_confidence": "low",
 "estimate_evidence": "needs handle != -1 and preset < 300; resolves the hash to an archetype, reads its +0x294 bit 2, looks a float up in the table the PERSCHAR dirt natives use (143e45f90) and applies it to the handle via 142778a70; true when found; only a native.cs wrapper calls it"
}
```
