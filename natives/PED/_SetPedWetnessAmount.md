---
ns: PED
confidence: verified-high
---
## _SET_PED_WETNESS_AMOUNT

```c
// 0x8F175D3406300A44
void _SET_PED_WETNESS_AMOUNT(Ped ped, float amount);
```

Sets how wet a ped is, as a raw float where 0 is dry and 1 is fully wet. The value is stored without clamping and drains back down by itself over time.

### Behaviour

The value is written to the wetness state of the ped and can be read back with `GetPedWetnessAmount` and with `GetPedWetnessLevel`; both return the value just set. Values outside 0..1 (for example 1.7, 2.5 or -0.4) are stored as given and read back unchanged.

The wetness then dries by itself: in a test, 0.8 had dropped to about 0.75 after 60 frames. Scripts that want a ped to stay soaked (crop dusting, a stunt plane) call it every few frames.

### Usage in the game's scripts

Scripts call `SetPedWetnessHeight(ped, 1.0)` just before, then pass 1.0 to soak the ped or 0.0 to dry it. `SetPedWetnessFadeTarget` writes only the level field (the one `GetPedWetnessLevel` reads) and leaves the amount alone; `ClearPedWetness` resets the state.

The visible effect (wet skin, soaked shorts and top, wet hair) shows on the player with a value of 1.0 combined with the height set to 1.0.

## Parameters
* **ped**: The ped to make wet.
* **amount**: Wetness, 0.0 for dry to 1.0 for fully wet. Not clamped.

## Examples
Soak the player and read the wetness back

```lua
local ped = PlayerPedId()
SetPedWetnessHeight(ped, 1.0)
SetPedWetnessAmount(ped, 0.8)
print(('wetness amount: %.2f'):format(GetPedWetnessAmount(ped)))
```

## Research
```json
{
 "rva": "0x04BDAAC0",
 "calls": 21,
 "arg_cells": 3,
 "return_cells": 0
}
```
