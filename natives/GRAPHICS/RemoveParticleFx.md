---
ns: GRAPHICS
confidence: corroborated
---
## REMOVE_PARTICLE_FX

```c
// 0x863676D6BA6A670A
void REMOVE_PARTICLE_FX(int ptfxHandle, BOOL unused);
```

Releases a looped particle effect handle returned by the _START_PTFX_LOOPED_* natives, after it was stopped with STOP_PARTICLE_FX_LOOPED.

### Behaviour (from the code, not run in the game)
- Scripts call `STOP_PARTICLE_FX_LOOPED(handle, false)` and then `REMOVE_PARTICLE_FX(handle,...)` (82 call sites), often guarded by `DOES_PARTICLE_FX_LOOPED_EXIST(handle)`, and then clear their stored handle.
- The handler does nothing for a handle of 0 or below. For a positive handle it marks the effect object (a byte at +0x25 of the object found for the handle) and then calls a method of the current game script's thread object (slot +0xA8) with the handle.
- The second argument is not read by the handler. Scripts pass true (79 calls) or false (3 calls).

### Why it was not run
The handler fetches the current script thread object (+0x378 of the thread, through 0x140A54D90) and calls through it without a null check. vi-scripting runs scripts without a game script, so the call would fault and could leave the native lock taken. The effect start natives that produce a valid handle depend on the same thread object.

### Uncertain
What the called thread method does exactly (unregistering the handle from the script, killing the effect immediately or letting it fade) was not determined.

## Parameters
* **ptfxHandle**: Handle of a looped particle effect, as returned by the _START_PTFX_LOOPED_* natives. A value of 0 or below is ignored.
* **unused**: Not read by the handler. Scripts pass true or false.

## Research
```json
{
 "rva": "0x03C114D0",
 "calls": 82,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x459598F579C98929 (REMOVE_PARTICLE_FX)"
}
```
