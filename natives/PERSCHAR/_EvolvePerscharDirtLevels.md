---
ns: PERSCHAR
aliases: ["_EVOLVE_PLAYER_DIRT_LEVELS"]
confidence: verified-medium
---
## _EVOLVE_PERSCHAR_DIRT_LEVELS

```c
// 0x1C1C58030AAA1665
BOOL _EVOLVE_PERSCHAR_DIRT_LEVELS(Hash perscharHash, int interval, int applyRates);
```

Ages the stored dirt of a persistent character: each dirt zone whose last update is at least the given interval old goes up one level, and the call returns true if any zone did.

### What it does

A persistent character (Lucia, Jason) keeps a list of dirt zones in its record: `lowerzone` (`0x186C51D3`), `upperzone` (`0x6B1510E2`), `headzone` (`0xA40C2AD1`) and `handzone` (`0xBA9DBD81`). Each zone holds a level (an integer; Jason's zones are at 1, Lucia's at -1 in the game as found), the time of its last update, and a dirt amount.

For every zone the native does the following:

- If the level is below 5 and more than `interval` has passed since the zone's last update (measured on the character's own play-time counter, not on the world clock), the level goes up by one, the update time is set to now and the zone's amount is recomputed and pushed to the ped. The call then returns true.
- Otherwise the level and the update time are left alone, but the amount is still recomputed from the level and pushed to the ped, and the call returns false.

The amount is pulled toward the level (about one sixth per level, a level-1 head or hand zone settles near 0.17 to 0.33). It is the same value `SetPerscharDirtZoneLevel` writes, so repeated calls move each amount a little each time and it can differ from the one before the call even when the result is false.

### Arguments

The game script that uses it passes the same value twice: `86400 + x`, a day in seconds. The interval is compared as an unsigned 32-bit number, so a very large value such as `2147483647` means no zone is ever due. The last argument must be non-zero to use the per-zone dirt rate; with 0 the rate counts as 0.0.

### Failure cases

An unknown character or a hash of 0 returns false and changes nothing.

### Side effects

The call alters the dirt amounts of a real character even when it returns false, so a script that only wants to read the dirt should not call it. A call that returns true also rewrites the stored level and update time, which a script cannot put back; that branch was not run in the game.

## Parameters
* **perscharHash**: Hash of the persistent character, for example joaat('player_jason').
* **interval**: Seconds of the character's play-time counter that must have passed since a zone's last update before its level goes up. Scripts pass 86400 (one day) plus a stored offset.
* **applyRates**: Non-zero to use the per-zone dirt rate when computing the new amount; 0 treats the rate as 0.0. Scripts pass the same value as interval, so it is always non-zero.

## Return value
true if at least one dirt zone went up a level, false if none was due or the character is unknown.

## Examples
Re-apply Jason's dirt amounts without ageing any zone

```lua
local neverDue = 2147483647
local evolved = EvolvePerscharDirtLevels('player_jason', neverDue, 1)
print(('dirt levels evolved: %s'):format(tostring(evolved)))
```

## Research
```json
{
 "rva": "0x03E83FA0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "same perschar record as 0xBC7A; per dirt-zone key, if level<5 and elapsed>=interval increments the level, re-stamps it and pushes it through _SET_PERSCHAR_DIRT_ZONE_LEVEL's callee 0x142771f40; returns true if any changed. Script passes 86400+x | adjudicated (new)"
}
```
