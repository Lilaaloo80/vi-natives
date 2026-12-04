---
ns: PERSCHAR
confidence: verified-medium
---
## _GET_PERSCHAR_INDEX_FROM_PED_INDEX

```c
// 0xC2AFEF69CD5E1C47
Entity _GET_PERSCHAR_INDEX_FROM_PED_INDEX(Ped ped);
```

Returns the persistent-character handle of a ped, or the null entity when the ped is not a persistent character.

### Notes

Scripts call it on the player ped to learn which protagonist is being played: `_GET_PERSCHAR_INFO_HASH(_GET_PERSCHAR_INDEX_FROM_PED_INDEX(PLAYER_PED_ID()))` is compared with `Hash("player_lucia")` or `Hash("player_jason")`. The result is the same two-cell handle `_QUERY_PERSCHAR_INDEX_FROM_HASH` returns for that character, so the two can be compared with `==`.

The null entity (nil) and a handle that is not a ped (a vehicle was tested) both give the null entity. The handler takes the game's native lock and needs no mission script.

### Uncertain

Only the player ped was tried as a persistent character. An ordinary pedestrian was not tested: an attempt to fetch one with `GetClosestPed` did not give a handle that could be verified, so what a non-persistent ped returns is only known for the vehicle and null cases, not for a pedestrian.

## Parameters
* **ped**: The ped to look up, for example PlayerPedId(); nil is the null entity.

## Return value
The ped's persistent-character handle, or the null entity if it has none.

## Examples
Tell which protagonist the player is

```lua
local ped = PlayerPedId()
local current = GetPerscharIndexFromPedIndex(ped)
local lucia = QueryPerscharIndexFromHash('player_lucia')
local jason = QueryPerscharIndexFromHash('player_jason')
if current == lucia then
    print('The player ped is Lucia')
elseif current == jason then
    print('The player ped is Jason')
end
```

## Research
```json
{
 "rva": "0x04BCDD80",
 "calls": 10321,
 "arg_cells": 2,
 "return_cells": 2
}
```
