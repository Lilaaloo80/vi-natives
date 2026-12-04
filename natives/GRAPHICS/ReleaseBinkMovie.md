---
ns: GRAPHICS
aliases: ["_RELEASE_SCRIPTED_MAP_ANIMATION"]
confidence: rage.tools exe-ghidra-official
---
## RELEASE_BINK_MOVIE

```c
// 0x1F33DC2C833FD48B
void RELEASE_BINK_MOVIE(int binkMovie);
```

## Parameters
* **binkMovie**:

## Research
```json
{
 "rva": "0x03C10830",
 "calls": 40,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Releases resource type 0x21 by id through the streaming manager vfunc +0xa8; every call site runs SET_BINK_MOVIE_VOLUME/STOP_BINK_MOVIE on the same id first and then sets the id to -1."
}
```
