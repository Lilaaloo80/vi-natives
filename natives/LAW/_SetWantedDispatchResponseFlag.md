---
ns: LAW
aliases: ["_SET_WANTED_INCIDENT_RESPONSE_FLAG"]
confidence: rage.tools estimate low
---
## _SET_WANTED_DISPATCH_RESPONSE_FLAG

```c
// 0xDE3A98CC00C0AD3D
void _SET_WANTED_DISPATCH_RESPONSE_FLAG(Player p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E91BD0",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: on the player's type-1 incident whose timers (+0xb1b4/+0xb1b8) are valid sets bit 39 of flags +0xb240 and with toggle also bit 26; scripts call it after _SET_WANTED_ESCAPE_TIME. Sorts _SET_WANTED_CUSTOM_..<x<_SET_WANTED_DISPATCH_SEARCH_.."
}
```
