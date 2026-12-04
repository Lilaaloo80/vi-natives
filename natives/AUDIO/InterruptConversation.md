---
ns: AUDIO
aliases: ["_INTERRUPT_SCRIPTED_CONVERSATION"]
confidence: rage.tools hash-proven
---
## INTERRUPT_CONVERSATION

```c
// 0xA3A3D0595FE75ED1
void INTERRUPT_CONVERSATION(int conversationId, Ped p1, Hash context, Hash voice, int flags, BOOL p5, BOOL p6, BOOL p7);
```

## Parameters
* **conversationId**:
* **p1**:
* **context**:
* **voice**:
* **flags**:
* **p5**:
* **p6**:
* **p7**:

## Research
```json
{
 "rva": "0x04BF5140",
 "calls": 2,
 "arg_cells": 9,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted gta5 hash 0xA018A12E5C5C2FA6 (INTERRUPT_CONVERSATION)"
}
```
