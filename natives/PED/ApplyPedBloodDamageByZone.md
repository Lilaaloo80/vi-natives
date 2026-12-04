---
ns: PED
confidence: rage.tools layout+scripthook-vi
---
## APPLY_PED_BLOOD_DAMAGE_BY_ZONE

```c
// 0x4D5D9DF525455468
void APPLY_PED_BLOOD_DAMAGE_BY_ZONE(Ped ped, float amount, float duration, float floor, float ceiling);
```

Changes a blood intensity value kept on the ped by a signed amount, clamped between 0 and 1, optionally fading to it over time. Game scripts only call it with a negative amount to take that value down.

### What the code does

The handler passes the four floats to a function that works on a block of the ped's own data holding three floats: the current level, the target level and the fade time left. The new target is the current level plus `amount`, clamped to 0..1. A positive amount is also limited by `ceiling`, and a negative amount is limited by `floor`. The level then moves to the target over a time that grows with `duration`; with a duration of 0 it is set at once.

### Usage in game scripts

The only call in the game scripts is made on the player while a scripted action removes damage decals. It runs right after three other natives called with `(ped, 0)` and passes `(-1.0, zone, 0.0, 1.0)`: take the whole level away, with floor 0 and ceiling 1. The third argument is read from the action's data as an integer, so the script may be passing a zone number where the function expects a duration.

### Observed in the game

No visible or readable effect was found. On a clean ped, `amount` 1.0 left `_IS_BLOODY` false and nothing appeared on screen. On a ped with blood on the hands (from a damage pack), calls with an amount of -0.5 and -1.0, also with a duration of 4, left `_IS_BLOODY` true, the dirt level at 1.0 and the blood on screen, so it does not clean the ped; `CLEAR_PED_BLOOD_DAMAGE` does. The value it changes is therefore not one of those readbacks, and the argument roles above come from the code only.

## Parameters
* **ped**: The ped whose blood value is changed.
* **amount**: Signed change of the blood level, added to the current level; the result is clamped to 0..1. Scripts pass -1.0.
* **duration**: Fade time scale: 0 applies the change at once, a larger value spreads it over time. Scripts pass an integer read from the action data.
* **floor**: Lowest level a negative amount may bring the value to. Scripts pass 0.0.
* **ceiling**: Highest level a positive amount may bring the value to. Scripts pass 1.0.

## Examples
Take the blood level of the player down to zero at once

```lua
local ped = PlayerPedId()
ApplyPedBloodDamageByZone(ped, -1.0, 0.0, 0.0, 1.0)
```

## Research
```json
{
 "rva": "0x04BC6910",
 "calls": 1,
 "arg_cells": 6,
 "return_cells": 0
}
```
