---
ns: AUDIO
aliases: ["SET_RADIO_STATION_MUSIC_ONLY"]
confidence: rage.tools iter1-medium
---
## _SET_RADIO_STATION_MUSIC_ONLY

```c
// 0xFD2745E884486216
void _SET_RADIO_STATION_MUSIC_ONLY(int radioStation, BOOL toggle);
```

## Parameters
* **radioStation**:
* **toggle**:

## Research
```json
{
 "rva": "0x04BF92E0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04BF92E0/0x04C02D20 (2/0): resolves station in 0x14ab5cdf8 via 0x1409c9040 (as FREEZE_RADIO_STATION +0x650) and sets byte +0x652=bool; story script clubscuffle.cs calls (hash,1) before car radio setup; matches GTA5 AUDIO::SET_RADIO_STATION_MUSIC_ONLY in window. [skeptic: Sets an unnamed station byte (+0x652) with no "
}
```
