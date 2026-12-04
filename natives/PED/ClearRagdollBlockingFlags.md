---
ns: PED
confidence: verified-medium
---
## CLEAR_RAGDOLL_BLOCKING_FLAGS

```c
// 0x302FF5B42792EFE0
void CLEAR_RAGDOLL_BLOCKING_FLAGS(Ped ped, Hash flags);
```

Clears the given ragdoll blocking flags on a ped, the counterpart of SET_RAGDOLL_BLOCKING_FLAGS: each bit of the mask that was set by that native is turned off again.

The second argument is a bit mask, not a hash despite its declared type. Scripts pass 0x0007FFFF to clear everything, or one to three specific bits (16, 8192, 16384, 0x00020324, 0x00020360) in the same call as the matching SET_RAGDOLL_BLOCKING_FLAGS.

### Behaviour

- Only the bits present in the mask are touched; other flags stay as they are. After setting 0x00020360 and clearing 0x200, the flags of 0x40, 0x400 and 0x800 were still set.
- Clearing a bit that is not set does nothing, so 0x0007FFFF is a safe way to reset a ped.
- The mask is 21 bits wide (bits 0 to 20). Each bit is looked up in a table inside the game's executable and mapped to its own flag; the mapping is not the identity, so a bit of the mask does not correspond to the same bit of the stored value.
- The flags live on the ped's own game object and change immediately.
- There is no native to read the flags back; a script that needs to know the state has to remember what it set.

### Not observed

What each flag blocks (which kind of hit, fall or bump no longer ragdolls the ped) was not tested: only the stored flag state was read. Mask bits 0 to 5, 18 and 20 are kept in a second structure that was not read.

## Parameters
* **ped**: The ped whose flags are cleared.
* **flags**: Bit mask of the blocking flags to clear. 0x0007FFFF clears all the ones scripts use.

## Examples
Block ragdoll for a moment, then restore it

```lua
local ped = PlayerPedId()
local flags = 0x00020360
SetRagdollBlockingFlags(ped, flags)
Wait(1000)
ClearRagdollBlockingFlags(ped, flags)
```

## Research
```json
{
 "rva": "0x04BC8860",
 "calls": 148,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0xD86D101FCFD00A4B (CLEAR_RAGDOLL_BLOCKING_FLAGS)"
}
```
