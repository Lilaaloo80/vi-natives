---
ns: PED
confidence: verified-high
---
## CLEAR_PED_WETNESS

```c
// 0x255BC181638DF889
void CLEAR_PED_WETNESS(Ped ped);
```

Removes all wetness from a ped: the wetness amount and wetness level read back by a script drop to 0 at once.

Scripts call it on the player and on other peds, for example when a scene starts or a character is moved, so nothing wet carries over.

### Behaviour

- The values returned by the wetness amount getter and by the wetness level getter both fall from whatever they held (0.6 and 1.0 were tried) to 0.0 immediately; there is no fade.
- Calling it on a ped that is already dry changes nothing.
- A ped wetted with a wetness height of 1.0 and a wetness amount of 1.0 is dry again after one call; the wetness height does not have to be reset.
- Setting only the outfit wetness level on a dry player left both getters at 0.0 in the tests, so the effect on the outfit level alone was not observed.

## Parameters
* **ped**: The ped to dry. Works on the player ped.

## Examples
Soak the player, then dry them

```lua
local ped = PlayerPedId()
SetPedWetnessHeight(ped, 1.0)
SetPedWetnessAmount(ped, 1.0)
Wait(1000)
ClearPedWetness(ped)
print(GetPedWetnessAmount(ped))
```

## Research
```json
{
 "rva": "0x04BC8650",
 "calls": 134,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x9C720776DAA43E7E (CLEAR_PED_WETNESS)"
}
```
