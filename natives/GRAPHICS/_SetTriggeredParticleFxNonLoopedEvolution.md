---
ns: GRAPHICS
aliases: ["_SET_PARTICLE_FX_NON_LOOPED_EVOLUTION"]
confidence: rage.tools iter1-high
---
## _SET_TRIGGERED_PARTICLE_FX_NON_LOOPED_EVOLUTION

```c
// 0x0AD4C346F4CD486B
void _SET_TRIGGERED_PARTICLE_FX_NON_LOOPED_EVOLUTION(Hash p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C16920",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03C16920->143c23470 appends (hash,float) to 8-slot non-looped PTFX evolution queue 147bbccec/d10; treasurehuntercharter passes Hash(\"activity\") after _TRIGGER_PARTICLE_FX_NON_LOOPED_ON_ENTITY_BONE; sorts in SET_TRANSITION..START_ENTITY_FIRE."
}
```
