---
ns: WEAPON
confidence: verified-medium
---
## GET_CURRENT_PED_WEAPON

```c
// 0x465FE2ABC5781BB4
BOOL GET_CURRENT_PED_WEAPON(Ped ped, Hash* weaponHash, int slot, BOOL unknown4);
```

Gets the hash of the weapon a ped currently holds, 0x5595784F (unarmed) when nothing is drawn. The hash comes back as the second result.

### Results
The native returns true and writes the weapon hash through the out pointer p1 (in Lua: `local ok, weapon = GetCurrentPedWeapon(ped, nil, 0, false)`). With an invalid ped (entity 0) it returned false and a hash of 0.

### Slot (p2)
The handler (0x14213CCD0) treats p2 as a weapon slot index: -1 returns false straight away, small indexes are looked up in the ped's inventory. Scripts pass 0 in about 90% of calls. Slot 0 reported the drawn weapon; slot 1 reported the unarmed hash both with the player unarmed and with a weapon drawn. Slots above 1 were not tried.

### p3
Scripts pass true in about 5% of calls and false otherwise. The handler uses it to choose between two comparisons on the slot data, but no difference showed up in the results: with p3 true or false, in slots 0 and 1, armed and unarmed, the returned hash was the same. Its meaning is unresolved.

### Notes
The reported weapon follows `SET_CURRENT_PED_WEAPON` on the next frame when that call asks to equip at once; with the draw animation it takes a few hundred milliseconds.

## Parameters
* **ped**: The ped to query.
* **weaponHash**: Out pointer that receives the weapon hash (a 32-bit value). Pass nil in Lua; the hash is returned after the boolean.
* **slot**: Weapon slot index. 0 gives the weapon in hand; scripts almost always pass 0 and the other slot reported unarmed.
* **unknown4**: Unknown flag. No difference in the returned hash was seen between true and false.

## Return value
True when the ped and slot could be read, false for an invalid ped. The weapon hash itself comes back through the pointer.

## Examples
Check whether the player is holding a weapon

```lua
local ped = PlayerPedId()
local ok, weapon = GetCurrentPedWeapon(ped, nil, 0, false)
local armed = ok and weapon ~= 0x5595784F
print(ok, armed, weapon)
```

## Research
```json
{
 "rva": "0x04A82950",
 "calls": 1387,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x3A87E44BB9A01D54 (GET_CURRENT_PED_WEAPON)"
}
```
