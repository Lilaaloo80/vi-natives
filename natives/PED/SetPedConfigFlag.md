---
ns: PED
confidence: verified-medium
---
## SET_PED_CONFIG_FLAG

```c
// 0x40BE3B9CE6EC01B3
void SET_PED_CONFIG_FLAG(Ped ped, int flagId, BOOL value);
```

Sets or clears one of a ped's configuration flags, selected by index (0 to 1115).

### Behaviour

The flag is stored on the ped and can be read back at once with `GetPedConfigFlag`. Scripts use it very widely (over twenty thousand call sites) with indices up to the thousand range to change how a ped behaves; the meaning of each index was not documented here.

### Limits

- Valid indices are 0 to 1115 (`0x45B`). Index 1115 was set and cleared; index 1116 was ignored and read back `false`. The handler returns early above that range (Ghidra `0x141267310`), and also when the entity does not resolve to a ped.
- The value is treated as a truth value: an int such as 7 sets the flag.
- Some flags are set by default (on the player, index 4 reads `true`); clearing one is permanent until it is set again, so restore the previous value after a temporary change.

### Not measured

Only the player ped was tested; the effect of individual indices and the behaviour on a non-ped entity (expected from the code to be a no-op) were not run.

## Parameters
* **ped**: The ped whose flag is changed.
* **flagId**: Index of the configuration flag, 0 to 1115; larger values are ignored.
* **value**: True to set the flag, false to clear it.

## Examples
Turn a ped flag on, check it, then restore it

```lua
local ped = PlayerPedId()
local before = GetPedConfigFlag(ped, 2)
SetPedConfigFlag(ped, 2, true)
print(GetPedConfigFlag(ped, 2))
SetPedConfigFlag(ped, 2, before)
```

## Research
```json
{
 "rva": "0x04BD8670",
 "calls": 22824,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x1913FE4CBF41C463 (SET_PED_CONFIG_FLAG)"
}
```
