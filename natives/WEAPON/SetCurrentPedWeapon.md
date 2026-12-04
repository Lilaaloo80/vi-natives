---
ns: WEAPON
confidence: verified-medium
---
## SET_CURRENT_PED_WEAPON

```c
// 0xAB6883F352096D4D
void SET_CURRENT_PED_WEAPON(Ped ped, Hash weaponHash, BOOL equipNow, int unknown3, BOOL unknown4, BOOL unknown5, int unknown6);
```

Makes a weapon the ped's current (drawn) weapon, if the ped owns it. Pass the unarmed hash 0x5595784F to put the weapon away.

### Ownership
The weapon must already be in the ped's inventory. Asking for a weapon the player does not own (0x5875B5DC, a hash scripts use) did nothing: the current weapon stayed unarmed. The ped is not given the weapon; use the weapon-giving natives first. Entity 0 is ignored without error.

### Equip timing (p2)
With `equipNow` true the change is visible to `GET_CURRENT_PED_WEAPON` on the next frame (read after `Wait(0)`), for the best weapon and for the unarmed hash. With false the ped goes through the draw: at 0 and 100 ms the old weapon was still reported, at 400 ms the new one. The effect of p3 to p6 was not isolated; scripts pass `0, 0, 0, 4` in most calls (p3 0 in about 95% of the sampled calls, p4 and p5 0 in about 97%, p6 4 in about 90% and 0 otherwise), and the handler hands them unchanged to the game's weapon-switch routine (0x144AA2E50) after resolving the weapon in the inventory.

### Reading the result
`GET_CURRENT_PED_WEAPON` returns the hash of the weapon the ped currently holds, 0x5595784F when unarmed.

## Parameters
* **ped**: The ped whose current weapon changes.
* **weaponHash**: Joaat hash of the weapon to hold; it must be in the ped's inventory. 0x5595784F is unarmed. GET_BEST_PED_WEAPON returns a suitable hash.
* **equipNow**: True to switch immediately; false to play the draw animation first (the new weapon was reported after about 100 to 400 ms).
* **unknown3**: Unknown. Scripts pass 0 in almost every call, rarely 1.
* **unknown4**: Unknown. Scripts pass 0 in almost every call, rarely 1.
* **unknown5**: Unknown. Scripts pass 0 in almost every call, rarely 1.
* **unknown6**: Unknown. Scripts pass 4 in most calls and 0 in the others.

## Examples
Draw the player's best weapon

```lua
local ped = PlayerPedId()
local weapon = GetBestPedWeapon(ped, false, true)
SetCurrentPedWeapon(ped, weapon, true, 0, false, false, 4)
Wait(500)
local ok, current = GetCurrentPedWeapon(ped, nil, 0, false)
print(ok, current == weapon)
```

## Research
```json
{
 "rva": "0x04A8ECA0",
 "calls": 1819,
 "arg_cells": 8,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0xADF692B254977C0C (SET_CURRENT_PED_WEAPON)"
}
```
