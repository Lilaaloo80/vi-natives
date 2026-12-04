---
ns: LAW
aliases: ["_CONFIGURE_FEATURE_STATE"]
confidence: verified-medium
---
## _CONFIGURE_CLOTHING_HEAT

```c
// 0x08C4045CB9167622
void _CONFIGURE_CLOTHING_HEAT(int value, int id, BOOL enabled);
```

Stores how much heat the player's clothing gives a law faction, together with an on/off flag, in the faction's record.

### Behaviour

The game keeps one small record per faction id (the faction hash, such as `joaat('law')`). The first call for an id creates its record. This native writes the clothing half of the record: an integer `value` and the `enabled` flag. `ApplyAppearanceHeat` writes the appearance half of the same record, and the two halves do not affect each other.

The game also posts a `clothing_heat` message (hash `0x51501CF7`) from this call.

### Same value, other flag

The flag is only written together with a different value: calling the native with the value that is already stored but the opposite flag changes nothing, and the record keeps its old flag. To switch the heat off, pass a different value than the stored one (the example passes 0).

### How the game scripts use it

The script that drives the wanted-level display passes its current heat level as `value` and the area's law faction as `id`. It sets `enabled` to true when the player's clothing is being recognised, and to false when that stops (and then also clears the `clothing` blackboard entry).

No native reads the record back, and the effect on how law peds react to the player was not observed.

## Parameters
* **value**: Heat level to store for the faction's clothing. Scripts pass the current heat level of the law display. The flag is only updated when this differs from the stored value.
* **id**: Faction id: a hash such as joaat('law'), or the faction of the current area.
* **enabled**: Whether the clothing heat is active for this faction.

## Examples
Mark the player's clothing as heat for the law faction

```lua
local lawFaction = joaat('law')
ConfigureClothingHeat(3, lawFaction, true)
```

Switch the clothing heat off again

```lua
ConfigureClothingHeat(0, lawFaction, false)
```

## Research
```json
{
 "rva": "0x044BD980",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Same per-id record table as D317; stores (value, bool) at +4/+8 and posts joaat 'clothing_heat' (0x51501CF7) on change; shared.cs sets/clears it with flag 8, whose removal also passes Hash('clothing'). | adjudicated (new)"
}
```
