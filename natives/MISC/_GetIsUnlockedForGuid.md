---
ns: MISC
aliases: ["_GET_IS_ITEM_GUID_ACTIVE", "_GET_IS_TRACKED_ENTITY_ACTIVE"]
confidence: rage.tools r1-medium
---
## _GET_IS_UNLOCKED_FOR_GUID

```c
// 0x4EF42D5028285F5F
BOOL _GET_IS_UNLOCKED_FOR_GUID(Entity guid);
```

## Parameters
* **guid**:

## Return value

## Research
```json
{
 "rva": "0x04A83960",
 "calls": 75,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "True when the guid's content record (map 0x14a922c10) lacks lock flag +0x24 bit0, or the guid is in set 0x147bd6168 that 0x7467 _SET_UNLOCKED_FOR_GUID fills. Getter twin; MISC guid family like _GET_IS_BLOCKED_FOR_GUID; fits RIGHT_HEADLIGHT..ENGINE."
}
```
