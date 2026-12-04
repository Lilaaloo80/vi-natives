---
ns: ENTITY
aliases: ["_SET_SHOULD_ENTITY_BE_TARGETABLE"]
confidence: rage.tools iter2-medium
---
## _SET_SHOULD_ENTITY_BE_TARGETTABLE

```c
// 0x4B19141A09177B76
void _SET_SHOULD_ENTITY_BE_TARGETTABLE(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C16120",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Gets/creates targeting component 0x3b (shared with _SET_ENTITY_TARGETTABLE) and sets/clears bit 0 of flags +0x10 with change callback. Scripts clear it beside SET_OBJECT_TARGETTABLE(0); set on a heli. Between _SET_SHOCKING_EVENT.. and _SET_SIGN_TEXT.."
}
```
