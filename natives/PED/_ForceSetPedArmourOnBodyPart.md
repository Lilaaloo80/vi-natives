---
ns: PED
confidence: rage.tools exe-ghidra-medium
---
## _FORCE_SET_PED_ARMOUR_ON_BODY_PART

```c
// 0xD4074D363491668F
void _FORCE_SET_PED_ARMOUR_ON_BODY_PART(Ped ped, float armour, int bodyPart, BOOL applyDamage);
```

Sets the armour value of one body part of a ped that already wears armour on that part, either by writing the value directly or by dealing the missing amount as damage.

### Body parts

The part index runs from 0 to 5: 0 head, 1 torso, 2 left arm, 3 right arm, 4 left leg, 5 right leg. Scripts map the hit zone of a damage event to this index and read the current value with `GetPedArmourOnBodyPart`.

### Behaviour

- A ped has one armour record per body part. If the record of `bodyPart` holds no armour item (`GetPedArmourOnBodyPart` returns -1), the call does nothing.
- With `applyDamage` false, `armour` is stored in the record as is.
- With `applyDamage` true and `armour` lower than the current value, the difference (capped at the current value) is applied to the ped as armour damage through the damage system instead of being written. With `applyDamage` true and a value that is not lower, the value is stored directly.
- A script that damages armour reads the part value, subtracts the damage, clamps at 0 and writes the result back with `applyDamage` true.

### Not observed in the game

No ped available during testing had armour on any body part (the player, the partner and nearby peds all read -1 for parts 0 to 5), and the ways tried to give one armour (`SetPedArmour`, `SetPedAlertness` with an armour profile, per-zone armour health) did not create any. The behaviour above comes from the game code, not from an observed change.

## Parameters
* **ped**: The ped whose armour record is changed.
* **armour**: The armour value to set on the body part.
* **bodyPart**: Body part index: 0 head, 1 torso, 2 left arm, 3 right arm, 4 left leg, 5 right leg.
* **applyDamage**: When true and the value is lower than the current one, the difference is applied as armour damage instead of being written directly.

## Examples
Wear down the torso armour of a ped after a hit

```lua
local ped = PlayerPedId()
local damage = 10.0
local current = GetPedArmourOnBodyPart(ped, 1)
if current > 0.0 then
    ForceSetPedArmourOnBodyPart(ped, math.max(current - damage, 0.0), 1, true)
end
```

## Research
```json
{
 "rva": "0x04BCA200",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "body-part armour record (shared with _GET_PED_ARMOUR_ON_BODY_PART) updated in damage comp 0x15 +0x188+part*0x18, or with bool and value<=0 applies damage (APPLY_DAMAGE_TO_PED path); script writes back reduced _GET_PED_ARMOUR_ON_BODY_PART",
 "estimate": "PED::_FORCE_SET_PED_ARMOUR_ON_BODY_PART",
 "estimate_confidence": "low",
 "estimate_evidence": "confidence:low: (ped, value, part, bool): FUN_142b84b60(ped, part) armour record (float +0, item +0x10); FUN_142b84ba0 stores the value, or with the bool and value<=0 FUN_142b836f0 removes the item; script reads 0x8A0D, subtracts damage, writes back; name forced into FORCE_PED_TO_OPEN_PARACHUTE..0x6938, the verb is the weak part"
}
```
