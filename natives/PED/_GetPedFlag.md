---
ns: PED
confidence: verified-medium
---
## _GET_PED_FLAG

```c
// 0x25561F473062A7F5
BOOL _GET_PED_FLAG(Ped ped, int flagId);
```

Returns whether a gameplay flag, selected by a small index, is set on a ped; the flags are the ones written by the ped gameplay-flag setter.

### Behaviour

The flag store is separate from the one used by `GetPedConfigFlag` / `SetPedConfigFlag`: it is two bit masks on the ped's configuration object, and the native returns `true` if the bit is set in either of them (Ghidra `0x144BCC640` -> `0x144BE9DC0` -> `0x141323450`: bit `index` of the dword array at `+0x2F0`, or of the one at `+0x2F4`).

The masks are written by the native hashed `0x1EA21DD31BB8EA95` (`SET_PED_GAMEPLAY_FLAG`, arguments ped, index, value, selector; handler `0x144BD8E60`, which sets or clears the bit in the mask chosen by the last argument). In a test, setting index 3 with selector `false` made this native return `true`, clearing it returned `false`, and the same with selector `true` also returned `true`, so either mask satisfies the check.

### Observed

- On Lucia on foot, indices 0 to 70 returned `true` only for 0, 5, 6, 7, 11, 12, 15, 18 and 19.
- A vehicle entity, entity 0 and an index of 5000 all returned `false` without any fault.
- Scripts test index 20 on the player (`bankheistpreprescuesafecracker.cs:6570`) and index 3 on a ped they handle, clearing it again when set (`coastguardcargoship.cs:256-258`).

### Uncertain

The meaning of each index is unknown. From the disassembly the two masks are addressed as `base + (index / 32) * 4` from `+0x2F0` and `+0x2F4`, so indices of 32 and above appear to overlap the other mask; no script was seen using such indices and this was not tested. The result of a large index such as 5000 is not bounds-checked in the code that was read, so its `false` may just be memory content.

## Parameters
* **ped**: The ped whose gameplay flag is read.
* **flagId**: Index of the gameplay flag; scripts use small values such as 3 and 20.

## Return value
True if the flag is set in either of the ped's two flag masks, false otherwise (including for entities that are not peds).

## Examples
List the gameplay flags set on the player among the first 71

```lua
local ped = PlayerPedId()
local set = {}
for i = 0, 70 do
    if GetPedFlag(ped, i) then set[#set + 1] = i end
end
print(table.concat(set, ','))
```

## Research
```json
{
 "rva": "0x04BCC640",
 "calls": 8,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Tests bit flag in either bitmask at +0x2f0/+0x2f4 of ped component type 0x20; scripts call 0x1EA21DD31BB8EA95(ped, 3, 0, 0) when it is set, i.e. its setter. Which flag set is not known. | blind second reading: _GET_PED_FLAG_STATE"
}
```
