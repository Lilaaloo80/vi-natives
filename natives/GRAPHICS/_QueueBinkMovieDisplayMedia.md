---
ns: GRAPHICS
aliases: ["_QUERY_SCREEN_MAP_ENTITY", "_QUEUE_ENTITY_RANGE_QUERY"]
confidence: rage.tools estimate low
---
## _QUEUE_BINK_MOVIE_DISPLAY_MEDIA

```c
// 0xE0FCB7D6D18D9593
int _QUEUE_BINK_MOVIE_DISPLAY_MEDIA(int p0, int p1, int p2, float p3, float p4, BOOL p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Return value

## Research
```json
{
 "rva": "0x03C10090",
 "calls": 4,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "LOW: slot 0-7 indexes the bink handle table 14ab42e40 (as _SET_BINK_MOVIE_FROM_HASH), refills its 0x1c record, submits a type-0x21 op; returns slot or -1. shared.cs passes media id + _TRY_GET_DISPLAY_MEDIA_INFO data, 1000/FLT_MAX."
}
```
