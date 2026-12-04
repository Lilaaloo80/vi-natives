---
ns: ENTITY
aliases: ["_SET_ENTITY_RENDER_SETTINGS", "_SET_ENTITY_REPORT_EVENTS"]
confidence: rage.tools iter2-medium
---
## _SET_ENTITY_RENDER_TARGETS

```c
// 0x1490BD4CB4A1F498
void _SET_ENTITY_RENDER_TARGETS(Entity p0, Any* p1, Any* p2, Any* p3, Any* p4, int p5, BOOL p6, BOOL p7);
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
 "rva": "0x03C14BC0",
 "calls": 1,
 "arg_cells": 9,
 "return_cells": 0,
 "evidence": "Builds count 0x38-byte descriptors (name hash, fmt 28/29, -1,-1 size, 2 BOOLs) and posts them for the entity as request 0x2b in the render-target system; formats array ignored. Map-entity twin 0x5AAB. RenderScorched<NAME<Rotation"
}
```
