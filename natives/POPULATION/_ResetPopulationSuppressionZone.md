---
ns: POPULATION
aliases: ["_CANCEL_POPULATION_SUPPRESSION_ZONE"]
confidence: rage.tools estimate low
---
## _RESET_POPULATION_SUPPRESSION_ZONE

```c
// 0x96291E167A78F88C
void _RESET_POPULATION_SUPPRESSION_ZONE();
```

## Research
```json
{
 "rva": "0x044FCD80",
 "calls": 4,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: leaf, zeroes 0x149E25664 (countdown) and 0x149E25668 (radius), the zone twin of 0x3940's timer at 0x149E25660; always called right after 0x3940 in the same resets and sorts after it."
}
```
