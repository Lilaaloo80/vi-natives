---
ns: GRAPHICS
aliases: ["_ACTIVATE_SCENE_LIGHT_SAMPLER"]
confidence: rage.tools estimate low
---
## _ACTIVATE_SCRIPT_LIGHTS

```c
// 0x8A1A5522F534D835
void _ACTIVATE_SCRIPT_LIGHTS();
```

## Research
```json
{
 "rva": "0x044FBBD0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: light manager 0x14a02d000 idle->state 1, registers request 0x8A2DC969 and two streaming loads; twin of 0x901C teardown; gamemodes calls once at setup. Noun forced: window needs > ACTIVATE_PHYSICS, so not MANAGED."
}
```
