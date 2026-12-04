---
ns: AUDIO
confidence: rage.tools estimate low
---
## _SET_AMBIENT_EMITTER_RADIO_FADE_TIME

```c
// 0x9C96C0E5219EB926
BOOL _SET_AMBIENT_EMITTER_RADIO_FADE_TIME(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF8250",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: store-0 emitter by hash; value<0 clears, else pushes an int on the +0x78 stack, the radio struct's f_28 slot (141704fa0). Scripts pass 0, and 2000 right before 0xAAF5 turns the emitter radio off. Window forces AMBIENT_E."
}
```
