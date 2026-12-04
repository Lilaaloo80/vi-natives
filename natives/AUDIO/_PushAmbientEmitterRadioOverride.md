---
ns: AUDIO
confidence: rage.tools iter2-medium
---
## _PUSH_AMBIENT_EMITTER_RADIO_OVERRIDE

```c
// 0x0D4C773BA6E9C6E8
BOOL _PUSH_AMBIENT_EMITTER_RADIO_OVERRIDE(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF7320",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Hash looked up in store 0 (as 0xAAF5/0x9C96/0xC7AD), radio settings struct parsed by 141976f80 (station, f_10 list, f_14 genre, f_18) and applied by 144c05810 like _PUSH_ENTITY_RADIO_OVERRIDE; scripts then set the emitter volume 0xC7AD."
}
```
