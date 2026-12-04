---
ns: AUDIO
aliases: ["_GET_LOCAL_PLAYER_AUDIO_FLAG"]
confidence: rage.tools iter2-medium
---
## _GET_LOCAL_PLAYER_RADIO_IS_ON

```c
// 0x5B3F2FC4B516FABC
BOOL _GET_LOCAL_PLAYER_RADIO_IS_ON();
```

## Return value

## Research
```json
{
 "rva": "0x04BF4590",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Radio manager 14ab5cdf8 -> local player's radio emitter entity, returns its byte +0x3d7, the radio-on flag _GET_ENTITY_RADIO_IS_ON reads per entity; sorts between _GET_LISTENER_PED_IN_SCRIPTED_CONVERSATION and GET_MUSIC_PLAYTIME."
}
```
