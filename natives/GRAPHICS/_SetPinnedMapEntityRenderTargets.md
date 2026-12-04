---
ns: GRAPHICS
aliases: ["_SET_PINNED_MAP_ENTITY_RENDER_SETTINGS", "_SET_PLAYER_TERRITORY_ENTRIES"]
confidence: rage.tools iter2-medium
---
## _SET_PINNED_MAP_ENTITY_RENDER_TARGETS

```c
// 0x5AABB75840D3E886
void _SET_PINNED_MAP_ENTITY_RENDER_TARGETS(int p0, Any* p1, Any* p2, Any* p3, Any* p4, int p5, BOOL p6, BOOL p7);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:

## Research
```json
{
 "rva": "0x03C15B10",
 "calls": 1,
 "arg_cells": 8,
 "return_cells": 0,
 "evidence": "Map-entity twin of 0x1490: resolves the map entity (143c21b20, as _GET_SCRIPT_RENDER_ID_OF_MAP_ENTITY) then the same descriptor build and 0x2b post; caller passes hash 0x74546DE7,28,-1,-1 beside _SET_BINK_MOVIE_FROM_HASH. Photo..<NAME<Portable.."
}
```
