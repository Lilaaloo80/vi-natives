---
ns: POPULATION
aliases: ["_REMOVE_AMBIENT_DENSITY_OVERRIDE", "_REMOVE_AMBIENT_POPULATION_OVERRIDE"]
confidence: rage.tools estimate low
---
## _REMOVE_AMBIENT_PED_FILTER

```c
// 0xCEB595D07A05F84F
void _REMOVE_AMBIENT_PED_FILTER();
```

## Research
```json
{
 "rva": "0x04505550",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: zeroes the single global ped-filter struct 0x1492db2c0..0x1492db330 and frees its two lists; 0xFF04DAC2's submit clears the same globals before refilling. Scripts call it before _SET_ALL_POLICE_IGNORE_PED(player,0)."
}
```
