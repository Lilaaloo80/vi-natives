---
ns: HUD
aliases: ["_UI_CREDITS_IS_FINISHED"]
confidence: rage.tools estimate low
---
## _UI_CREDITS_FINISH

```c
// 0xD89EAB9077B010AB
BOOL _UI_CREDITS_FINISH(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044CC2F0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: (hash)->bool; posts message vtable 146687a30 with the hash on the credits UI channel (149e24e10) and returns its reply byte, same shape as _UI_CREDITS_START/RELEASE; introprologue calls it right before _UI_CREDITS_RELEASE. Verb guessed."
}
```
