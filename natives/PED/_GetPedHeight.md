---
ns: PED
confidence: verified-high
---
## _GET_PED_HEIGHT

```c
// 0x8DEE048BE2B6E330
float _GET_PED_HEIGHT(Ped ped);
```

Returns the height of a ped in metres. It reads 1.620 for Lucia and 1.869 for Jason, and 0.0 for an entity that is not a ped.

### Values

- Lucia measures 1.620 m, Jason 1.869 m. A small animal measured about 0.40 m, so the value follows the body of the ped, not only the human characters.
- Passing a handle that is not a ped (an invalid entity or a missing vehicle) returns `0.0`.

### How scripts use it

Game scripts normalise it to a 0-1 range with `clamp((height - 1.62) / 0.4, 0, 1)`, which spans 1.62 m to 2.02 m, and use the raw value to place things above the head (a marker or a capsule test at the ped's height).

## Parameters
* **ped**: The ped to measure.

## Return value
The height of the ped in metres, or 0.0 if the entity is not a ped.

## Examples
Normalise the player's height between 1.62 m and 2.02 m

```lua
local ped = PlayerPedId()
local height = GetPedHeight(ped)
local tallness = math.max(0.0, math.min(1.0, (height - 1.62) / 0.4))
print(('Height %.3f m, tallness %.2f'):format(height, tallness))
```

## Research
```json
{
 "rva": "0x04BCCCB0",
 "calls": 32,
 "arg_cells": 2,
 "return_cells": 1
}
```
