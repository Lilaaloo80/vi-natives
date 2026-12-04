---
ns: PED
confidence: verified-medium
---
## SET_PED_WETNESS_ENABLED_THIS_FRAME

```c
// 0xF84ACFE64AB7A1B6
void SET_PED_WETNESS_ENABLED_THIS_FRAME(Ped ped);
```

Does nothing in this build: the handler only resolves the ped it is given and returns.

A script calls it every frame while it keeps a character soaked (the crop-dusting mission does), but here the handler converts the ped handle and discards the result, without touching the ped's wetness data. Calling it on the player for 60 frames changed nothing in that data and left the ped untouched. Use `_SET_PED_WETNESS_AMOUNT` and `SET_PED_WETNESS_HEIGHT` to wet a ped.

## Parameters
* **ped**: The ped. It is looked up and ignored.

## Examples
Call it every frame, as the game's scripts do

```lua
local ped = PlayerPedId()
for _ = 1, 60 do
    SetPedWetnessEnabledThisFrame(ped)
    Wait(0)
end
```

## Research
```json
{
 "rva": "0x04BDAB50",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0xB5485E4907B53019 (SET_PED_WETNESS_ENABLED_THIS_FRAME)"
}
```
