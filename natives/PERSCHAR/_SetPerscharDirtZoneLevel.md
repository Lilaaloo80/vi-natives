---
ns: PERSCHAR
confidence: verified-medium
---
## _SET_PERSCHAR_DIRT_ZONE_LEVEL

```c
// 0x5599F0AA2537F0C7
void _SET_PERSCHAR_DIRT_ZONE_LEVEL(Hash perscharHash, Hash zoneHash, float level);
```

Stores a dirt level from 0.0 to 1.0 for one body zone of a playable character (head, upper body, lower body or hands) and applies it to that character's ped.

### Behaviour
The game looks the character up by its info hash, then finds the entry of the given zone in the character's stored zone list, and writes the level into that entry. It then looks up the character's ped and applies the zone to it through the game's ped dirt table. The call does nothing when the level is outside 0.0 to 1.0 (both ends are accepted), when the character has no record, or when the character's record has no entry for that zone. No entry is ever created.

In a test the table of such records held only the two playable characters, Lucia and Jason; each has four zone entries, all at 0.0 when the game starts: `headzone` (0xA40C2AD1), `upperzone` (0x6B1510E2), `lowerzone` (0x186C51D3) and `handzone` (0xBA9DBD81).

### Observed effect
The stored level reads back exactly as it was set, and each zone keeps its own level. Setting the head to 0.8 and the upper and lower body to 0.4 did not change `_GET_PED_DIRT_LEVEL` (it stayed at about 1.06 before and after) and nothing visible changed on the ped, so the level behaves as the stored state of the zone: the dirt itself on the ped comes from damage packs and is removed with `_RESET_SPECIFIC_PERSCHAR_DIRT_ZONE_BY_HASH`.

No native was found that reads the level back as a plain value; the handler of `GET_PLAYER_DISMOUNT_TIMESTAMP` reads the same zone entry (a found flag, then the stored fields and the level), and the game's own scripts use it that way.

### How the game uses it
A dirt-cleaning callback in the game mode sets the head, upper and lower zones to 0 for the zones that were washed. Another script helper sets a zone to a level it has just read for the same character and zone, to re-apply it.

## Parameters
* **perscharHash**: Info hash of the playable character, as returned by `_GET_PERSCHAR_INFO_HASH` (for example `joaat('player_lucia')`).
* **zoneHash**: Hash of the dirt zone: `joaat('headzone')`, `joaat('upperzone')`, `joaat('lowerzone')` or `joaat('handzone')`. A zone the character has no entry for is ignored.
* **level**: Dirt level of the zone, from 0.0 (clean) to 1.0 (fully dirty). A value outside that range is ignored.

## Examples
Set a different dirt level on the head, the upper body and the legs of the player

```lua
local perscharHash = GetPerscharInfoHash(GetPerscharIndexFromPedIndex(PlayerPedId()))
SetPerscharDirtZoneLevel(perscharHash, joaat('headzone'), 0.8)
SetPerscharDirtZoneLevel(perscharHash, joaat('upperzone'), 0.4)
SetPerscharDirtZoneLevel(perscharHash, joaat('lowerzone'), 0.4)
```

## Research
```json
{
 "rva": "0x03E90EE0",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(perschar hash, zone hash, float 0..1) -> void: 142771f40 clamps the float, finds the perschar record (DAT_1478aba10) zone entry and stores it at +0xc, then applies the zone from the peddirt table DAT_14ab569f8 to the ped; scripts pass 0xA40C2AD1 headzone, 0x6B1510E2, 0x186C51D3 with 0"
}
```
