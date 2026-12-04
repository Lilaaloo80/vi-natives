---
ns: ANIMSCENE
aliases: ["IS_CUTSCENE_PLAYING"]
confidence: rage.tools iter1-medium
---
## _IS_CUTSCENE_PLAYING

```c
// 0x5729033625EDA6F2
BOOL _IS_CUTSCENE_PLAYING();
```

## Return value

## Research
```json
{
 "rva": "0x04BF56C0",
 "calls": 36,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "0x04BF56C0/0x01D7B350 (0/1): runs AnimScene precondition 0x141d7b380 then queries active scene registry; 36 calls (airportheistbondbusintro.cs defers objectives alongside IS_PLAYER_SWITCH_IN_PROGRESS); non-official as CUTSCENE ns is gone & ACTIVE/PLAYING tie."
}
```
