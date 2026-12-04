---
ns: PLAYER
aliases: ["_GET_MUTUAL_RELATIONSHIP_BONUS"]
confidence: rage.tools estimate low
---
## _GET_NET_RELATIONSHIP_SCORE

```c
// 0xCE7040474F13BC24
int _GET_NET_RELATIONSHIP_SCORE();
```

## Return value

## Research
```json
{
 "rva": "0x045006F0",
 "calls": 3,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: 0 unless relationship manager level +0x194 == 2, else stat(0x7D37A82D)*0.01*(stat(0xF1ACEF1C)-stat(0x7B63028A)); script feeds it to 0x33D2 for jason and lucia. Noun guessed."
}
```
