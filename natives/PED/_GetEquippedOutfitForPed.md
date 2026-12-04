---
ns: PED
confidence: verified-medium
---
## _GET_EQUIPPED_OUTFIT_FOR_PED

```c
// 0xC876053467457493
int _GET_EQUIPPED_OUTFIT_FOR_PED(Ped ped);
```

Returns the hash of the outfit a ped was given when it was created or dressed, or 0 when the ped has no outfit layer.

### Result

The hash identifies the outfit layer applied to the ped's appearance, the same hash scripts compare against to know which outfit a ped wears. The value is returned as a sign-extended integer: mask it with `& 0xFFFFFFFF` before comparing or printing it as hex.

### Zero

The call returns 0 when the ped does not exist or has no outfit layer (an invalid ped is fine), when the layer is a composite one, and for the player characters, whose appearance is built from kits: the player returned 0 even though `GetActivePerscharOutfitHash` gave a hash for the same character. Use `GetEquippedItemKitDataForPed` to see what a player character wears.

### Peds of the same model

Two peds of one model do not always report the same outfit: outfits are chosen per ped when it is created.

## Parameters
* **ped**: The ped whose outfit is read.

## Return value
The outfit hash of the ped, or 0 when it has none. The value is sign-extended, so mask it with `0xFFFFFFFF`.

## Examples
Print the outfit of the player and of the peds around

```lua
local playerOutfit = GetEquippedOutfitForPed(PlayerPedId()) & 0xFFFFFFFF
print(('Player outfit: 0x%08X'):format(playerOutfit))

local out = GetPedNearbyPeds(PlayerPedId(), nil, 0)
local count, first, size = Memory.ReadScriptArray(out:ReadInt64(0))
local outfits = {}
for i = 0, (count or 0) - 1 do
    local ped = Memory.ReadEntity(first + i * size)
    outfits[#outfits + 1] = { model = GetEntityModel(ped), outfit = GetEquippedOutfitForPed(ped) & 0xFFFFFFFF }
    print(('Ped model 0x%X wears outfit 0x%08X'):format(outfits[#outfits].model, outfits[#outfits].outfit))
end
```

## Research
```json
{
 "rva": "0x03E855A0",
 "calls": 138,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(ped) -> uint: ped +0x9c -> appearance component (FUN_1450a16e0, component 7); if +0x154 is set, first layer of +0x158 (+0x3e0); returns its hash unless the layer type nibble is 3 (composite); scripts compare it with outfit hashes (0x64A56FFB, 0xAEA1125F) before requesting a change; after _GET_ENTITY_FROM_ITEM, before GET_FRAME_COUNT"
}
```
