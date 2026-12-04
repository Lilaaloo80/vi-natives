---
ns: LAW
aliases: ["_AMBIENT_FEATURE_SET_STATE"]
confidence: verified-medium
---
## _APPLY_APPEARANCE_HEAT

```c
// 0xD317566F3DD50699
void _APPLY_APPEARANCE_HEAT(int value, int id, BOOL enabled);
```

Stores how much heat the player's appearance gives a law faction, together with an on/off flag, in the faction's record.

### Behaviour

The game keeps one small record per faction id (the faction hash, such as `joaat('law')`). The first call for an id creates its record. This native writes the appearance half of the record: an integer `value` and the `enabled` flag. `ConfigureClothingHeat` writes the clothing half of the same record, and the two halves do not affect each other.

The game also posts an `appearance_heat` message (hash `0x12BAD7BD`) from this call.

### Same value, other flag

The flag is only written together with a different value: calling the native with the value that is already stored but the opposite flag changes nothing, and the record keeps its old flag. To switch the heat off, pass a different value than the stored one (the example passes 0).

### How the game scripts use it

The script that drives the wanted-level display passes its current heat level as `value` and the area's law faction as `id`. It sets `enabled` to true when the player's appearance is being recognised, and to false when that stops (and then also clears the `appearance` blackboard entry).

No native reads the record back, and the effect on how law peds react to the player was not observed.

## Parameters
* **value**: Heat level to store for the faction's appearance. Scripts pass the current heat level of the law display. The flag is only updated when this differs from the stored value.
* **id**: Faction id: a hash such as joaat('law'), or the faction of the current area.
* **enabled**: Whether the appearance heat is active for this faction.

## Examples
Mark the player's appearance as heat for the law faction

```lua
local lawFaction = joaat('law')
ApplyAppearanceHeat(2, lawFaction, true)
```

Switch the appearance heat off again

```lua
ApplyAppearanceHeat(0, lawFaction, false)
```

## Research
```json
{
 "rva": "0x044BCBF0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Under lock finds/adds the 20-byte record for id, stores (value, bool) at +0xc/+0x10 and posts joaat 'appearance_heat' (0x12BAD7BD) on change; shared.cs sets/clears it with flag 1, whose removal also passes joaat 'appearance' (0xD96BFFE7). | adjudicated (new)"
}
```
