---
ns: PERSCHAR
aliases: ["_DECREASE_PLAYER_DIRT_LEVELS"]
confidence: verified-high
---
## _DECREASE_PERSCHAR_DIRT_LEVELS

```c
// 0xBC7A23E46395D471
BOOL _DECREASE_PERSCHAR_DIRT_LEVELS(Hash perscharHash, int minLevel);
```

Lowers by one the dirt level of every dirt zone of a persistent character that is above a given minimum, and returns whether any zone changed.

### Behaviour

Each persistent character that can get dirty (the two playable characters) has four dirt zones, each with an integer level. For every zone whose level is greater than `minLevel`, the level goes down by exactly one per call, the zone's timestamps are refreshed and its dirt intensity is recomputed from the new level (level 0 gives intensity 0). Levels run from 0 to 5; a clean character can sit at -1, which is never lowered by a minimum of 0 or more.

The result is `true` if at least one zone changed (the change is then pushed to the character's ped), and `false` when nothing was above the minimum, when the hash is 0, or when the character has no dirt record.

### Usage in scripts

Scripts call it with a minimum of 0 about 90 seconds after the character left a horse or came out of water, so the dirt gained during the ride fades one level at a time. The counterpart that raises levels is _EVOLVE_PERSCHAR_DIRT_LEVELS.

### Notes

The levels are not readable through a native. Only the intensities can be read back with _GET_PLAYER_PERSCHAR_DIRT_INTENSITY.

## Parameters
* **perscharHash**: Hash of the persistent character whose dirt is lowered, for example the hash of "player_jason".
* **minLevel**: Zones at this level or below are left alone. Only zones with a level strictly greater than this are lowered by one.

## Return value
true if at least one dirt zone was lowered, false otherwise.

## Examples
Wash one dirt step off a character

```lua
local perscharHash = joaat('player_jason')
local changed = DecreasePerscharDirtLevels(perscharHash, 0)
print(changed and 'Dirt went down one level' or 'Nothing to wash off')
```

## Research
```json
{
 "rva": "0x03E83A50",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "finds the perschar record (table 0x1478aba10), and for each dirt-zone key (ResetPerscharDirt helper) decrements the level when above arg2 and re-stamps its times; returns true if any changed. Twin of the increasing 0x1C1C; gamemodes calls it 90 s after dismount | adjudicated (new)"
}
```
