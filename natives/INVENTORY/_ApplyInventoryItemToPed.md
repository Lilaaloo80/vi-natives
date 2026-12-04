---
ns: INVENTORY
confidence: rage.tools exe-ghidra-adjudicated
---
## _APPLY_INVENTORY_ITEM_TO_PED

```c
// 0x33E80177B03DA5B6
BOOL _APPLY_INVENTORY_ITEM_TO_PED(Ped ped, Any itemKey, int itemKeyFlags, BOOL modeFlag);
```

Applies an appearance item key, obtained from an outfit request, to a ped and refreshes the ped's look. Returns false when the key is not valid.

### Arguments

The item key is 12 bytes and takes two arguments: the first 8 bytes (`itemKey`) and the last 4 bytes (`itemKeyFlags`). Scripts pass it as a single 12-byte value. A key is the handle an asynchronous outfit request such as `_REQUEST_OUTFIT_FOR_BODY_TYPE_FROM_KIT` produces; an empty key is the zero handle with the flag byte `0xFF` at offset 11.

### Behaviour

The native first checks the key: a key whose first integer is 0, or that no appearance request produced, is refused and the native returns false without touching the ped. For a valid key it resolves the ped, applies the appearance with a mode derived from the last argument (`2 - flag`) and, for a persistent character's ped, updates that character's outfit.

The scripts' own wrapper never calls it for Jason or Lucia: it is used on other peds, such as the cast of a mission.

### Limits

A valid key can only come from a game task that a Lua script cannot wait for, so only the refusal of invalid keys can be observed from a vi-scripting script.

## Parameters
* **ped**: The ped that receives the appearance. Scripts never pass Jason or Lucia.
* **itemKey**: The first 8 bytes of the 12-byte appearance key (two integers). Zero is refused.
* **itemKeyFlags**: The last 4 bytes of the appearance key. The empty key has 0xFF000000 here.
* **modeFlag**: Selects the apply mode: the native uses mode `2 - modeFlag`. Scripts pass true (1) for a stored item and false for others.

## Return value
True when the key was valid and the appearance was applied, false when the key was refused or the ped could not be resolved.

## Examples
Try an appearance key on a nearby ped

```lua
local buffer = NativeBuffer(16)
GetClosestPed(GetEntityCoords(PlayerPedId(), false), 30.0, true, true, buffer, false, false, false, 0)
local ped = buffer:ReadEntity(0)
local applied = ApplyInventoryItemToPed(ped, 0, 0xFF000000, true)
print(applied)
```

## Research
```json
{
 "rva": "0x03E82A30",
 "calls": 18,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "Validates the 12-byte item key, resolves the ped, calls the _ADD_INVENTORY_ITEM_TO_PED core with mode 2-p3, then updates the perschar outfit (_SET_PERSCHAR_OUTFIT helpers); scripts pass non-player peds and a stored item. | adjudicated (A)"
}
```
