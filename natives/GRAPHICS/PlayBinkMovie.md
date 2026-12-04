---
ns: GRAPHICS
aliases: ["_PLAY_SCRIPTED_MAP_ANIMATION"]
confidence: rage.tools exe-ghidra-official
---
## PLAY_BINK_MOVIE

```c
// 0xA5016779EEC949E3
void PLAY_BINK_MOVIE(int binkMovie);
```

## Parameters
* **binkMovie**:

## Research
```json
{
 "rva": "0x03C0FCD0",
 "calls": 22,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "resolves the bink movie handle (shared with DRAW_BINK_MOVIE/_PAUSE_BINK_MOVIE) and sets its playing state bits +0x4f8; scripts call it right after SET_BINK_MOVIE_VOLUME/SET_BINK_MOVIE_AUDIO_FRONTEND on the same handle"
}
```
