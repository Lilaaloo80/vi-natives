---
ns: PLAYER
aliases: ["SET_SPECIAL_ABILITY_MULTIPLIER"]
confidence: rage.tools estimate low
---
## _SET_SNEAK_PROXIMITY_MIN_DISTANCE

```c
// 0x7CFBFA5CE1F132D0
void _SET_SNEAK_PROXIMITY_MIN_DISTANCE(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04508A50",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: demoted official. Stores global float; its only reader squares it vs a squared entity distance, 0 = off: a distance, not a multiplier. bankheistsetup sets 4.0/0.5 beside sneak-noise setters; reset sits after _RESET_SNEAK_NOISE_RADIUS."
}
```
