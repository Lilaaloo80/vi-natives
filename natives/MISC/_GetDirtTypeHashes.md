---
ns: MISC
confidence: verified-high
---
## _GET_DIRT_TYPE_HASHES

```c
// 0x38363B4EA1F48A64
Any _GET_DIRT_TYPE_HASHES();
```

Returns the list of dirt zone hashes that the local player's character can get dirty in: the lower body, the upper body, the head and the hands.

Takes no arguments. The result is a script array of `Hash` values, four bytes per entry, which the game's own scripts loop over with a `foreach`; it is `0` when the game has no such list.

### Reading the result

The returned value is the address of the array, not the hashes themselves. `Memory.ReadScriptArray` gives its count, the address of its first element and the size of one element (4); each element is read with `Memory.ReadUInt`. The array belongs to the scripts' memory and is reclaimed after the next `Wait`, so read it in the tick of the call.

### The zones

In the game the list holds four hashes, in this order:

| Hash | Name |
| --- | --- |
| `0x186C51D3` | `lowerzone` |
| `0x6B1510E2` | `upperzone` |
| `0xA40C2AD1` | `headzone` |
| `0xBA9DBD81` | `handzone` |

These are the zone hashes that the persistent-character dirt natives take, such as `_SET_PERSCHAR_DIRT_ZONE_LEVEL` and `_RESET_SPECIFIC_PERSCHAR_DIRT_ZONE`. The game's scripts call this native after checking that a ped is wet (`_GET_PED_WETNESS_AMOUNT` of at least 0.5, or after `SET_PED_WETNESS_HEIGHT`), then look up a timestamp for each zone of the character.

## Return value
The address of a script array of `Hash` values (four bytes each), one per dirt zone of the local player's character; `0` when there is none.

## Examples
List the dirt zones of the player's character

```lua
local zoneNames = {
    [joaat('headzone')] = 'head',
    [joaat('upperzone')] = 'upper body',
    [joaat('lowerzone')] = 'lower body',
    [joaat('handzone')] = 'hands',
}

local count, first, size = Memory.ReadScriptArray(GetDirtTypeHashes())
local zones = {}
for index = 0, (count or 0) - 1 do
    zones[#zones + 1] = Memory.ReadUInt(first + index * size)
end

for _, zone in ipairs(zones) do
    print(('0x%08X: %s'):format(zone, zoneNames[zone] or 'unknown'))
end
```

## Research
```json
{
 "rva": "0x03E85240",
 "calls": 4,
 "arg_cells": 0,
 "return_cells": 1,
 "estimate": "MISC::_GET_DIRT_TYPE_HASHES",
 "estimate_confidence": "low",
 "estimate_evidence": "No args; builds a HashString[] (type 0xFB9ED3D410EDB0D9) from a list keyed by the local player's character record (+0x348); scripts call it after _GET_PED_WETNESS_AMOUNT>=0.5 / SET_PED_WETNESS_HEIGHT and foreach the entries. Noun is a guess."
}
```
