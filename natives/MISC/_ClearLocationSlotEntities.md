---
ns: MISC
aliases: ["_CLEAR_OWNED_SCRIPT_ENTRIES"]
confidence: rage.tools iter2-medium
---
## _CLEAR_LOCATION_SLOT_ENTITIES

```c
// 0x42E6BD7968107E3E
void _CLEAR_LOCATION_SLOT_ENTITIES();
```

## Research
```json
{
 "rva": "0x03CCE330",
 "calls": 26,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Removes every 12-byte {thread, location, slot} entry the running script owns from list 0x1492dfad0 (filled by _SET_ENTITY_FOR_CONTENT_LOCATION_SLOT) and releases each with 14066f280(loc, slot, 0). Co-occurs with _CLEAR_POSITION_OVERRIDE_FOR_LOCATION_SLOT."
}
```
