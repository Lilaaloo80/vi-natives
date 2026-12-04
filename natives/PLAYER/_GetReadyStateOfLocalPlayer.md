---
ns: PLAYER
confidence: rage.tools estimate low
---
## _GET_READY_STATE_OF_LOCAL_PLAYER

```c
// 0xE8EB16D7A1645CA2
int _GET_READY_STATE_OF_LOCAL_PLAYER();
```

## Return value

## Research
```json
{
 "rva": "0x045016A0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: 0 with no local player or when a session check holds; 3 if local ped missing or its +0x680 state is unset, else 0x12; shared.cs returns it for field 0x451E6F23. Sorts after _GET_PRESET_INDEX_OF_LIGHT; noun guessed."
}
```
