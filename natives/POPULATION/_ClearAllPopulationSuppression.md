---
ns: POPULATION
aliases: ["_CLEAR_AMBIENT_POPULATION_SUPPRESSION"]
confidence: rage.tools estimate low
---
## _CLEAR_ALL_POPULATION_SUPPRESSION

```c
// 0x1AA6FC204BED798C
void _CLEAR_ALL_POPULATION_SUPPRESSION();
```

## Research
```json
{
 "rva": "0x044FD000",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: () resets population-script manager 0x149e256f0 under its lock: drains its queue, destroys two pools, empties both cooldown maps 0xC38B/0x23B6 fill. Called on character switch (worldevents) and a story reset flag. Noun guessed."
}
```
