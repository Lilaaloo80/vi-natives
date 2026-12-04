---
ns: PED
confidence: verified-medium
---
## GET_PED_CONFIG_FLAG

```c
// 0x376D4AEC811ACEE7
BOOL GET_PED_CONFIG_FLAG(Ped ped, int flagId);
```

Returns whether a given configuration flag (index 0 to 1115) is set on a ped.

### Behaviour

The counterpart of `SetPedConfigFlag`: a flag set with the setter is read back immediately, and clearing it makes the getter return `false` again. The handler (Ghidra `0x144BCC150` then `0x142145910`) takes the entity as two cells, then the index, and returns `true` when the bit is set in either of two flag masks of the ped's configuration object.

### Edge cases observed

- Index 1116 or more, a negative index, entity 0, and a vehicle entity all return `false`; none of them faults.
- On Lucia on foot, indices 0 to 40 returned `true` only for 4, 13, 22, 23 and 31.

### Not measured

The meaning of each index, and the flags of non-player peds, were not documented.

## Parameters
* **ped**: The ped whose flag is read.
* **flagId**: Index of the configuration flag, 0 to 1115; out-of-range values return false.

## Return value
True if the flag is set on the ped, false if it is clear, the index is out of range, or the entity is not a ped.

## Examples
List the configuration flags set on the player among the first 41

```lua
local ped = PlayerPedId()
local standing = GetPedConfigFlag(ped, 4)
print(standing)
local set = {}
for i = 0, 40 do
    if GetPedConfigFlag(ped, i) then set[#set + 1] = i end
end
print(table.concat(set, ','))
```

## Research
```json
{
 "rva": "0x04BCC150",
 "calls": 263,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x7EE53118C892B513 (GET_PED_CONFIG_FLAG)"
}
```
