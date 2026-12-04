---
ns: MAP
confidence: rage.tools estimate low
---
## _IS_STORED_ROUTE_TO_BLIP

```c
// 0x8F65275C99A73674
BOOL _IS_STORED_ROUTE_TO_BLIP(int p0, Blip p1, BOOL p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x045039E0",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: blip must exist; mode 0 tests it against route lists +0x20/+0x330, mode 1 against +0x350/+0x660 of the route registry (first list gated by arg 3). Same mode split as 0x0CC0 (add route). Coord twin 0x78E4. Window IsSpecialAbilityEnabled..IsStory."
}
```
