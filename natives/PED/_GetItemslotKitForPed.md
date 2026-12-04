---
ns: PED
confidence: verified-high
---
## _GET_ITEMSLOT_KIT_FOR_PED

```c
// 0x8822848B713C385E
int _GET_ITEMSLOT_KIT_FOR_PED(Ped ped, int kit);
```

Returns the state hash a ped's worn kit is in (joaat('base') for the default state), or 0 when the ped does not wear that kit.

A kit is one piece of a ped's appearance (a garment, hair, a body shape). Each kit a ped wears sits in a slot together with a state hash. Most kits are in the `base` state (`joaat('base')`, 0x44E21C90). Some use another state: for example a pair of shoes, shorts or body hair on the player.

The native finds the slot of the given kit among the ped's appearance slots and returns the state stored with it. The result is the same state hash that `_GET_EQUIPPED_ITEM_KIT_DATA_FOR_PED` lists next to each worn kit.

### Notes
- The result is a 32-bit hash: mask it with `& 0xFFFFFFFF` before printing it as hex.
- 0 means the kit is not worn (or is unknown). It is the value to test before reading anything else about the kit.
- Scripts pair it with `_DOES_KIT_EXIST` and `IS_META_PED_USING_COMPONENT`: they first check that the ped wears the kit, then compare the returned state against the states the kit offers (for example `Down` or `raised` for a bandana) to know how it is currently worn.
- Reading only: nothing changes on the ped.

## Parameters
* **ped**: The ped whose appearance is read.
* **kit**: Hash of the kit to look for among the ped's worn kits.

## Return value
The state hash of the worn kit (joaat('base') for the default state), or 0 when the ped does not wear it.

## Examples
Tell whether a kit is worn and in which state

```lua
local ped = PlayerPedId()
local shoes = 0xDC09F658
local state = GetItemslotKitForPed(ped, shoes)
if state == 0 then
    print('The shoes kit is not worn')
else
    print(('The shoes kit is worn, state %08X'):format(state & 0xFFFFFFFF))
end
```

## Research
```json
{
 "rva": "0x03E86040",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: ped appearance comp (+0x9c) equipped-kit list +0x160/+0x168 (read by _GET_EQUIPPED_ITEM_KIT_DATA_FOR_PED): finds entry key==arg, returns entry +8, else 0; callers then use _DOES_KIT_EXIST/_GET_KIT_CATEGORY. Window GET_ITEMSET_SIZE..GET_KEY_FOR."
}
```
