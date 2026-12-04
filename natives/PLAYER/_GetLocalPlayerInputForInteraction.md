---
ns: PLAYER
aliases: ["_GET_MAPPED_INPUT_FOR_PLAYER_ACTION"]
confidence: rage.tools iter2-medium
---
## _GET_LOCAL_PLAYER_INPUT_FOR_INTERACTION

```c
// 0x53D9A003883D029E
int _GET_LOCAL_PLAYER_INPUT_FOR_INTERACTION(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044FFCC0",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "FUN_144517c10: interaction (class 0xD5CBB7E8) input id +0x2E8/+0x2EA mapped through the local control set (FUN_140bb77e0 -> +0x128); result fed to PAD._GET_INPUT_ACTION_FOR_SCRIPT. Window forces GetLocalPlayer*: InfoMapValue<X<InteractionActive"
}
```
