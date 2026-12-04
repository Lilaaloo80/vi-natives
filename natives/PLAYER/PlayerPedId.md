---
ns: PLAYER
confidence: verified-medium
---
## PLAYER_PED_ID

```c
// 0x6471F11FF69D8A77
Ped PLAYER_PED_ID();
```

Returns the ped entity of the character the local player is controlling. It takes no argument and is the usual way to get the player's ped before calling any native that needs an entity.

### Result
- The result is an `Entity`, an opaque two-cell handle that prints like `Entity(0x82132f11f97b66f6:0x200036b128aa8)`. Compare handles with `==` and pass them to any native that takes an entity.
- In the game the handle refers to an existing entity (`DoesEntityExist` is true), `IsPedAPlayer` is true for it, and it is the player's ped. Two consecutive calls returned equal handles.
- The scripts call it at about 99,700 call sites, mostly to pass the player's ped to another native, and to test whether an entity reported by an event is the player (`entity == PlayerPedId()`).

### Not verified
- Disassembly only (the decompiler failed): the handler zeroes a 16-byte result and fills it from the player-ped lookup only when a manager global is non-null and the lookup finds a ped, so an all-zero (null) entity looks possible when there is no player ped yet. A second fallback lookup exists in that code and was not followed. A null result was never observed in the game.
- Behaviour inside a vehicle, after death, or after a character switch was not tested.
- In one console probe `GetPlayerPed(PlayerId())` returned a null entity while `PlayerPedId()` returned the valid ped, and `PlayerId()` returned a large value (60745807664); the reason was not investigated, so prefer `PlayerPedId()` to get the local player's ped.

## Return value
The player's ped as an Entity handle (two cells); the handle of an existing player ped while the game is running.

## Examples
Read the player's position and heading

```lua
local playerPed = PlayerPedId()
local coords = GetEntityCoords(playerPed)
local heading = GetEntityHeading(playerPed)
print(('Player ped %s at %.1f, %.1f, %.1f, heading %.0f'):format(tostring(playerPed), coords.x, coords.y, coords.z, heading))
```

## Research
```json
{
 "rva": "0x04504480",
 "calls": 99718,
 "arg_cells": 0,
 "return_cells": 2,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x096275889B8E0EE0 (PLAYER_PED_ID)"
}
```
