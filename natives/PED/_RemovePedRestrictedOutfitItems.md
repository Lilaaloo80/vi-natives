---
ns: PED
aliases: ["_REMOVE_PERSCHAR_PED"]
confidence: verified-descriptive
---
## _REMOVE_PED_RESTRICTED_OUTFIT_ITEMS

```c
// 0x115D54F1C14FDA93
BOOL _REMOVE_PED_RESTRICTED_OUTFIT_ITEMS(Ped ped);
```

Takes off the items a ped wears from a fixed list of restricted outfit categories, so that a scripted outfit can be put on without them. Returns true on success, false when the ped does not exist.

### What it removes

The game keeps a fixed list of six outfit category hashes: `0xA9B16C2E`, `0xDFB2BD42`, `0x0242A48F`, `0xD45CC3CE`, `0xB451C220` and `0x637BC818`. The native removes every item of those categories from the ped's appearance. For one of the persistent characters (Lucia, Jason) the items are removed from the character's stored outfit and the ped is then refreshed. `GetKitCategory(kit)` gives the category of a worn kit, and `GetEquippedItemKitDataForPed(ped)` lists the kits a ped wears.

### When scripts call it

Scripts call it on Lucia's ped right before they rebuild her outfit, in a cutscene and in a heist finale, and in a game mode when she wears an item of category `0x00636E10` (`IsPedWearingItemInCategory`).

### Behaviour in the game

On a ped that wears no item of the six categories the call returns true and changes nothing: the number of kits the ped wears was the same before and after. The removal itself has not been observed, because kits cannot be put on a ped from a script yet.

## Parameters
* **ped**: The ped, or persistent character's ped, whose restricted items are taken off.

## Return value
True when the ped was found and its restricted items were removed (or there were none), false when the ped does not exist.

## Examples
Take off the restricted items before changing an outfit

```lua
local ped = PlayerPedId()
local removed = RemovePedRestrictedOutfitItems(ped)
print(removed)
```

## Research
```json
{
 "rva": "0x03E8F280",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "estimate": "PED::_REMOVE_PED_RESTRICTED_OUTFIT_ITEMS",
 "estimate_confidence": "low",
 "estimate_evidence": "ped counterpart of 0xE5F1: same 3-hash category list removed from the ped (1427ab720) or, for a perschar, from its stored collection then refreshed (1427c6390); scripts call it on Lucia when 0xEF64(ped,0x00636E10)"
}
```
