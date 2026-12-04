---
ns: PED
aliases: ["_REMOVE_PED_OUTFIT_ITEM"]
confidence: verified-medium
---
## _REMOVE_OUTFIT_KIT_FROM_PED

```c
// 0xD91AA37E72B91618
void _REMOVE_OUTFIT_KIT_FROM_PED(Ped ped, Hash kit);
```

Takes one kit (a piece of clothing, or a body shape kit) off a ped. Does nothing when the ped does not wear that kit.

### Behaviour

The game looks the kit up in the kit sets of the ped's model and removes it from the ped's appearance. A kit the ped does not wear is ignored: in the game, removing a kit the player did not wear left every kit the player wears as it was.

In a test on a character's partner ped, removing his `bodyshapeoverride` kit (`0x154286CD`) made `IsMetaPedUsingComponent` return false for it. Nothing a script can call without waiting on the game's asynchronous outfit tasks puts the kit back: the outfit setters and `ForceApplyOutfitFromCollectionToPed` did not restore it, and it came back only when the game was reloaded. Removing a kit from the player is therefore not undoable in the same session.

### How scripts use it

Scripts call it for each entry of an `IncludedKit` list (the kits an outfit is made of) when they undo an outfit on a ped, passing the ped and the kit hash of each entry. They never use it on Jason or Lucia through the generic outfit helpers, whose outfits go through the persistent character natives.

## Parameters
* **ped**: The ped to take the kit off.
* **kit**: The hash of the kit to remove.

## Examples
Take a body shape kit off a ped that wears it

```lua
local ped = PlayerPedId()
local kit = 0x154286CD
if IsMetaPedUsingComponent(ped, kit) then
    RemoveOutfitKitFromPed(ped, kit)
end
print(IsMetaPedUsingComponent(ped, kit))
```

## Research
```json
{
 "rva": "0x03E8F1D0",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "resolves the ped, checks the kit against its model's kit sets (DoesKitExist / second set) and removes it from the ped's appearance component (1427a9bc0/1427a9d10 then 142798b60); scripts loop over IncludedKit entries | blind second reading: _REMOVE_PED_KIT"
}
```
