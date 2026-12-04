---
ns: GRAPHICS
confidence: corroborated
---
## USE_PARTICLE_FX_ASSET

```c
// 0x3DCB22ED5EF24F80
void USE_PARTICLE_FX_ASSET(int assetNameHash);
```

Selects which particle effect asset the next _START_PTFX_LOOPED_* call takes its effect from, by the asset's name hash.

### Behaviour (from the code, not run in the game)
- The argument is the joaat hash of the particle asset name (scripts pass `Hash("scr_ie")`, `Hash("scr_story0_bh_fin")`, or a hash they stored when they requested the asset with `REQUEST_NAMED_PTFX_ASSET` / `_REQUEST_NAMED_PTFX_ASSET_ASYNC`).
- The handler only stores the hash in a global variable. The `_START_PTFX_LOOPED_AT_COORD` handler chain reads that global and sets it back to 0 right after it has been used, so the selection applies to one effect start only: scripts call this native immediately before every start.
- The asset has to be loaded first: scripts wait for `HAS_NAMED_PTFX_ASSET_LOADED` before calling this native.
- Nothing observable happens on its own, so it cannot be tested without starting an effect.

### Why it was not run
The effect start natives read the current script thread and fault when called from vi-scripting; this native has no getter and no visible effect by itself, and its handler goes through thread-local state with no null check.

### Uncertain
The handler also calls a routine that reads two values from thread-local state (result unused). Its purpose is unknown. Whether an unknown or unloaded hash is rejected at this call or only when the effect is started was not checked.

## Parameters
* **assetNameHash**: Hash of the particle asset name (for example Hash("scr_ie")) that the next effect start should use. The asset must be loaded.

## Research
```json
{
 "rva": "0x03C18490",
 "calls": 260,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xA10DB07FC234DD12 (USE_PARTICLE_FX_ASSET)"
}
```
