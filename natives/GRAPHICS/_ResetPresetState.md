---
ns: GRAPHICS
aliases: ["_RESET_POSTFX_STACK"]
confidence: rage.tools estimate low
---
## _RESET_PRESET_STATE

```c
// 0xC46319F18F5AA1F3
void _RESET_PRESET_STATE(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C11ED0",
 "calls": 90,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: resets the key's record in the 1475289b8/c0/d0/e0 maps (state +0x34=-1, +0x38=0); reset twin of _SET_LIGHTS_GROUP_STATE (scripts switch reset/set on the same key, 68 co-calls). Window ResetParticle..<x<ResetProp.. forbids RESET_LIGHTS."
}
```
