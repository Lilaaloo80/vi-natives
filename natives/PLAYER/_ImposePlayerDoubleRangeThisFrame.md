---
ns: PLAYER
aliases: ["_INHIBIT_PLAYER_CRIMES_THIS_FRAME", "_IGNORE_PLAYER_CRIMES_THIS_FRAME"]
confidence: rage.tools estimate low
---
## _IMPOSE_PLAYER_DOUBLE_RANGE_THIS_FRAME

```c
// 0xAE493F570ABD521B
void _IMPOSE_PLAYER_DOUBLE_RANGE_THIS_FRAME(Player p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04502890",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: sets bit 0x10 of local player +0x10A0 obj +0x14; its one reader (0x1414E4000, an AI ped-to-player range for squared-distance checks) returns 2x the tunable when set. Not GTA5 INCREASE_..._RANGE (that hash absent); Incr>Incl broke Hold..Include."
}
```
