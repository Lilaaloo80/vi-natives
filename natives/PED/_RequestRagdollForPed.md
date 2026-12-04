---
ns: PED
confidence: verified-medium
---
## _REQUEST_RAGDOLL_FOR_PED

```c
// 0x54B629567F80CD9A
BOOL _REQUEST_RAGDOLL_FOR_PED(Ped ped, Any request);
```

Puts a ped into a ragdoll for a requested time. The second argument is a 128-byte request block whose first int names the kind of ragdoll and whose next two ints give a minimum and a maximum duration in milliseconds. Returns true when the request was queued.

### Request block

The block is 128 bytes (`NativeBuffer(128)`, zeroed) and is read as follows:

| Offset | Type | Meaning |
| --- | --- | --- |
| `0x00` | Hash | Kind of ragdoll (see below) |
| `0x04` | int | Minimum time in milliseconds, `-1` for none |
| `0x08` | int | Maximum time in milliseconds, `-1` for none |
| `0x0C` | Hash | Only for `script`: the behaviour preset the ragdoll runs |
| `0x70` | 16 bytes | Only for `0xDE96CE13`: a vector the request carries |

Kinds the game's scripts use:

- `joaat('relax')` (`0x4349E22B`): the ped goes limp and falls where it stands. Only the two durations are read.
- `joaat('script')` (`0xE7A8CDF1`): ragdoll driven by a preset hash at `0x0C`. Scripts pass `0xAEF795DB` and usually follow with `ApplyForceToEntityCenterOfMass` to throw the ped.
- `0x1D381118`: a plain ragdoll with a minimum and a maximum, used by scripts for knock-downs and falls (for example 3000 to 4000 ms, or 200 to 300 ms).
- `joaat('Explosion')` (`0xDD91088F`): ragdoll from a blast. Its request carries vectors at `0x10`, `0x30`, `0x40`, `0x60` and `0x70`, a byte at `0x20` and an int at `0x50`; scripts fill it together with an explosion.
- `0xDE96CE13`: carries a vector at `0x70`.

### Duration

In the game, with the player ped, `relax` with a minimum of 1000 ms and a maximum of 1000 ms ragdolled for about 1100 ms, 1500/1500 for about 1600 ms, 3000/3000 for about 3100 ms and `0x1D381118` at 1500/1500 for about 1630 ms. The ped is a ragdoll (`IsPedRagdoll`) within roughly 40 to 50 ms of the call. With a minimum of 500 ms and a maximum of 2500 ms the ped was back on its feet after about 650 ms, so the minimum is what set the time there. The `script` kind with preset `0xAEF795DB` at 1000/1000 lasted about 1120 ms.

### Notes

- The result only says the request was accepted; use `IsPedRagdoll` to see the ragdoll start and end.
- With a ped that does not exist the native does nothing and returns false.

## Parameters
* **ped**: The ped to ragdoll.
* **request**: A zeroed 128-byte block describing the ragdoll: kind hash at offset 0, minimum and maximum duration in milliseconds at offsets 4 and 8, and kind-specific data after that.

## Return value
True if the request was queued on the ped.

## Examples
Knock the player ped down for a second and a half

```lua
local ped = PlayerPedId()
local params = NativeBuffer(128)
params:WriteInt(0, joaat('relax'))
params:WriteInt(4, 1500)
params:WriteInt(8, 1500)
local started = RequestRagdollForPed(ped, params)
print(started)
```

## Research
```json
{
 "rva": "0x04BD49E0",
 "calls": 130,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(ped, struct*) -> bool: FUN_144be4600 switches on struct f_0 and builds a 0x158 request for the ped; new: the type hashes resolve through the text table to 0xDD91088F \"Explosion\", 0x4349E22B \"relax\", 0xE7A8CDF1 \"script\" (the natural-motion behaviours explosion, relax, script control), f_4/f_8 are min/max ms (3000/4000), and callers follow with EXPLODE_VEHICLE, APPLY_FORCE_TO_ENTITY_CENTER_OF_MASS "
}
```
