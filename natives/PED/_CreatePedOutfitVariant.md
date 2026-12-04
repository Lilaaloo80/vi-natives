---
ns: PED
aliases: ["VI_CREATE_PED_ASYNC", "_CREATE_PED_ADVANCED"]
confidence: rage.tools estimate low
---
## _CREATE_PED_OUTFIT_VARIANT

```c
// 0x84FAC91ED5FE7B56
Any _CREATE_PED_OUTFIT_VARIANT(Any model, Vector3 coords, float heading, BOOL flag1, BOOL flag2, BOOL flag3, Any flag4, Any outfit, int flag5, BOOL flag6, Entity cancellationToken, int typeHandle);
```

Starts creating a ped of a given model at a position and heading, dressed with an outfit appearance obtained earlier, and returns an asynchronous task that completes with the new ped.

### Asynchronous

The native returns a task, not a ped. The game's scripts pass the task type handle as the last argument and wait for the task; the ped is its result. A vi-scripting script cannot wait for such a task yet, so the native was not called in the game and this page comes from reading the game's code.

### How the game's scripts call it

One script helper wraps it. It first checks that the model is a ped model. Unless its flags say otherwise it then asks `_REQUEST_OUTFIT_FROM_MODEL` for an outfit appearance for the model and waits for it. It then calls this native and waits again. Afterwards it releases the requested appearance and calls `SET_MODEL_AS_NO_LONGER_NEEDED` for the model.

The helper maps its own flag bits onto the native's booleans:

| Helper flag | Native argument |
| --- | --- |
| `2` set | `flag2` true |
| `4` not set | `flag3` true |
| `16` set | `flag4` true |
| `64` not set | `flag5` true |

The other helper flags act on the new ped: flag `8` not set freezes it while waiting on collision (`SET_ENTITY_SHOULD_FREEZE_WAITING_ON_COLLISION`) and flag `128` not set applies a further native to it. `flag1` is always `true` there. A script that wants a default-dressed ped passes an outfit made of 12 zero bytes, `flag1` and `flag2` false and the heading `0`.

### Related

The sibling natives `_CREATE_PED_OUTFIT` and `_CREATE_PED_VARIANT` are created the same way. The native's handler forwards its arguments to the game's core ped creation function with an extra argument fixed to 0.

## Parameters
* **model**: Hash of the ped model to create; the model is expected to be loaded.
* **coords**: World position of the new ped.
* **heading**: Heading of the new ped in degrees.
* **flag1**: Boolean flag; the game's helper always passes true, other scripts pass false.
* **flag2**: Boolean flag set from bit 2 of the helper's flags.
* **flag3**: Boolean flag set when bit 4 of the helper's flags is not set.
* **flag4**: Boolean flag set from bit 16 of the helper's flags.
* **outfit**: Outfit appearance handle obtained from `_REQUEST_OUTFIT_FROM_MODEL`, 12 bytes; zero for none.
* **flag5**: Boolean flag set when bit 64 of the helper's flags is not set.
* **flag6**: Boolean flag passed through from the caller; scripts pass false.
* **cancellationToken**: Cancellation token of the waiting script; cancelling it stops the creation.
* **typeHandle**: Type handle of the task's result type, filled in by the script runtime.

## Return value
A task that completes with the created ped; its result is the null entity when the creation failed.

## Research
```json
{
 "rva": "0x04BC8CF0",
 "calls": 3,
 "arg_cells": 14,
 "return_cells": 1,
 "estimate": "PED::_CREATE_PED_OUTFIT_VARIANT",
 "estimate_confidence": "low",
 "estimate_evidence": "(model, pos, heading, b x4, rot, b, ptr, token, type) -> Task<Handle>: ped create core FUN_14115b2f0 with its 4th arg 0 and one more bool than 0xC3A8; scripts await it for an entity",
 "scripthook_vi_guess": "VI_CREATE_PED_ASYNC",
 "scripthook_vi_confidence": "inferred-medium"
}
```
