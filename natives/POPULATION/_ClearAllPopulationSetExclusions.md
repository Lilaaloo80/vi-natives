---
ns: POPULATION
aliases: ["CLEAR_ALL_INCIDENTS", "_CLEAR_ALL_CACHED_ENTRIES"]
confidence: rage.tools estimate low
---
## _CLEAR_ALL_POPULATION_SET_EXCLUSIONS

```c
// 0x9C98EADF5915924A
void _CLEAR_ALL_POPULATION_SET_EXCLUSIONS();
```

## Research
```json
{
 "rva": "0x03E82F00",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: () frees every node of global hash maps 0x1498f7840/0x1498f7858; _CREATE_PED_POPULATION_SET skips set entries whose model hash is in 0x1498f7858. One storyhubs cleanup call. Window ARE_WITNESSES_ACTIVE..CLEAR_AREA, after _CLEAR_ACTIVE_*."
}
```
