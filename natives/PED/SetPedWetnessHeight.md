---
ns: PED
confidence: verified-medium
---
## SET_PED_WETNESS_HEIGHT

```c
// 0x2DA8E55FBB349BB8
void SET_PED_WETNESS_HEIGHT(Ped ped, float height);
```

Sets the wetness height stored on a ped, a value from 0 to 1.99 that the game's wetness system picks up. Scripts always pass 1.0 together with _SET_PED_WETNESS_AMOUNT to soak a character.

### Behaviour

The value is clamped to at most 1.99, which suggests a height in metres above the feet; this was not confirmed visually. Negative values are stored as they are. The call writes the height into the ped's wetness data and flags it as pending; the game's own wetness update then consumes it, so reading the value back a few frames later often shows the default of -1.

The height alone makes nothing wet: with `_SET_PED_WETNESS_AMOUNT` at 0 the ped stays dry. In the game the visible wet look (shiny skin, darker clothes) comes from the amount. With the amount at 1.0, heights of 0.3, 0.4, 1.0 and 1.99 looked the same on a standing ped, so no waterline could be seen.

`CLEAR_PED_WETNESS` resets the stored height to its default.

### Related natives

`_SET_PED_WETNESS_AMOUNT` and `_GET_PED_WETNESS_AMOUNT` set and read how wet the ped is.

## Parameters
* **ped**: The ped to wet.
* **height**: The wetness height, clamped to 1.99. Scripts always pass 1.0.

## Examples
Soak the player

```lua
local ped = PlayerPedId()
SetPedWetnessHeight(ped, 1.0)
SetPedWetnessAmount(ped, 1.0)
Wait(1000)
print(('Wetness: %.2f'):format(GetPedWetnessAmount(ped)))
```

## Research
```json
{
 "rva": "0x04BDAC40",
 "calls": 13,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x44CB6447D2571AA0 (SET_PED_WETNESS_HEIGHT)"
}
```
