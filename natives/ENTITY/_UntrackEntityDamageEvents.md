---
ns: ENTITY
aliases: ["_UNREGISTER_SCRIPT_EVENTS_FOR_ENTITY"]
confidence: rage.tools estimate low
---
## _UNTRACK_ENTITY_DAMAGE_EVENTS

```c
// 0x6033F30EB6812EBD
BOOL _UNTRACK_ENTITY_DAMAGE_EVENTS(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C17D80",
 "calls": 144,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: with a script handler, entity damage component (getter shared with CLEAR_ENTITY_LAST_DAMAGE_ENTITY) releases the delegate at +0x94 that 0xF6EC stores; returns handler present. Unregister can't sort here (> _UNSET_LIGHTING_OVERRIDES)"
}
```
