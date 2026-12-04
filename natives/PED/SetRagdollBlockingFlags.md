---
ns: PED
confidence: verified-medium
---
## SET_RAGDOLL_BLOCKING_FLAGS

```c
// 0x988D727BD996A138
void SET_RAGDOLL_BLOCKING_FLAGS(Ped ped, int flags);
```

Adds ragdoll-blocking flags to a ped: every bit set in the mask is turned on, and bits already on stay on. Scripts use it to stop given kinds of hits or bumps from knocking a ped down.

### The mask

The second argument is a bit mask of 21 flags (bits 0 to 20); higher bits are ignored, so `-1` turns on all 21. Flags are only ever added: `0` changes nothing, and `CLEAR_RAGDOLL_BLOCKING_FLAGS` turns flags off again with the same kind of mask. Scripts call it several times in a row with one flag each, or once with a combined mask (for example `0x7FFFF` minus a few bits).

### Flags scripts use

The values the scripts pass match the ragdoll-blocking flags of earlier games; the meaning below comes from where scripts set them and was not tested by provoking a ragdoll.

| Value | Likely trigger it blocks |
| --- | --- |
| 1 | Bullet impacts |
| 2 | Vehicle impacts (set on peds sitting in vehicles) |
| 4 | Fire (set on invisible helper peds) |
| 16 | Impact from the player |
| 32 | Explosions |
| 64 | Impacts from objects |
| 128 | Melee hits |
| 256 | Rubber bullets |
| 512 | Falls |
| 4096 | Also applies to dead peds |
| 8192, 16384 | Bumps from the player and from the player's ragdoll |

The remaining bits (8, 1024, 2048, 32768, 65536 and up) are set by scripts too, but their effect is not known.

### Storage

The flags are stored as single bits in two of the ped's data blocks, so the full mask can be read back from memory: after the call the stored bits equal the combined mask, and `CLEAR_RAGDOLL_BLOCKING_FLAGS` removes exactly the bits it is given. Setting flags does not make the ped ragdoll or stand up by itself; it only changes how later triggers are handled.

## Parameters
* **ped**: The ped whose ragdoll triggers are blocked.
* **flags**: Bit mask of the flags to turn on, bits 0 to 20; other bits are ignored. Flags already on stay on.

## Examples
Block three ragdoll triggers for a moment, then lift them

```lua
local ped = PlayerPedId()
SetRagdollBlockingFlags(ped, 16 | 8192 | 16384)
Wait(1000)
ClearRagdollBlockingFlags(ped, 16 | 8192 | 16384)
```

## Research
```json
{
 "rva": "0x04BDB3B0",
 "calls": 234,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0x26695EC767728D84 (SET_RAGDOLL_BLOCKING_FLAGS)"
}
```
