---
ns: MISC
confidence: rage.tools exe-ghidra-medium
---
## _TELEMETRY_EVENT_CREATE

```c
// 0x4B199C58F61C802A
int _TELEMETRY_EVENT_CREATE(Hash eventType, BOOL p1);
```

## Parameters
* **eventType**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044CAB40",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "141aaba80: takes a counter, finds the definition by hash (stride 0x38), inserts an instance in a map and returns its id; scripts create type 0x87B92255 then set field 0 (0x7530 entity) and field 4 (0xBA77)"
}
```
