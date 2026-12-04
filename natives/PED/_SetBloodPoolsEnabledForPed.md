---
ns: PED
confidence: verified-medium
---
## _SET_BLOOD_POOLS_ENABLED_FOR_PED

```c
// 0x6D1F986F8011C5A2
void _SET_BLOOD_POOLS_ENABLED_FOR_PED(Ped ped, BOOL toggle);
```

Enables or disables the blood pools a ped leaves when it is hurt or dies, by setting or clearing flag bits in the ped's damage data.

### Observed

The flag bits `0xA` at offset `+0x1408` of the ped's damage-set object are all clear by default (pools enabled). `SetBloodPoolsEnabledForPed(ped, false)` sets them (`0xA`), `true` clears them again; the change is immediate.

The visible pool on a dead ped was not captured: only the flag was measured.

### In scripts

Both scripts call it with `true` on a scripted ped right after `_ADD_BLOOD_POOLS_FOR_PED` and before setting the health to 0 (a staged kill), which makes sure the pools are enabled when the ped dies.

## Parameters
* **ped**: The ped whose blood pools are enabled or disabled.
* **toggle**: true to enable blood pools, false to disable them.

## Examples
Turn a ped's blood pools off, then on again

```lua
local ped = PlayerPedId()
SetBloodPoolsEnabledForPed(ped, false)
Wait(500)
SetBloodPoolsEnabledForPed(ped, true)
```

## Research
```json
{
 "rva": "0x04BD5D10",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(ped,bool) -> 144be3990: 1439e4470/4450 clear/set mask 0xA in +0x1408 of the ped damage-set object (140938fd0), siblings 0x2BDC/0xCB20; called right after _ADD_BLOOD_POOLS_FOR_PED before killing the ped | third blind reading agrees: _SET_BLOOD_POOLS_ENABLED"
}
```
