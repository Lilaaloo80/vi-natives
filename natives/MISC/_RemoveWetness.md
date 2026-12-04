---
ns: MISC
aliases: ["REMOVE_SCRIPT_FIRE_POSITION"]
confidence: rage.tools exe-behaviour-medium
---
## _REMOVE_WETNESS

```c
// 0x35DECF1A3B15507B
void _REMOVE_WETNESS();
```

Resets the weather's wetness to zero at once: the wetness level that builds up while it rains and the slower level that follows it are both set to 0.

### What it clears

The native takes no argument and addresses no ped. It writes 0 into two weather values of the game: the wetness level that rises while it rains and decays afterwards, and the slower level that trails the first one. Both are recomputed every frame from the current weather, so the reset lasts only while nothing wets the world again: with rain still falling they start to rise again at once.

### Usage in game scripts

Scripts call it right before `SET_WEATHER_TYPE` when they force a clear weather (`am_sunny`) for a scene or a mission start, and a story script calls it whenever `GET_RAIN_LEVEL` is 0 after it has cleared the rain, so that no puddle or wet look is left behind. `SET_WEATHER_TYPE` with its last argument set clears the same two values by itself.

### Ped wetness

A ped's own wetness (`SET_PED_WETNESS_HEIGHT`, `_SET_PED_WETNESS_AMOUNT`, `_SET_OUTFIT_WETNESS_LEVEL`, `CLEAR_PED_WETNESS`) is separate: this native does not touch it.

## Examples
Dry the world once the rain has stopped

```lua
if GetRainLevel() == 0.0 then
    RemoveWetness()
end
SetWeatherType('am_sunny', false, false, true, 180.0, false, true)
```

## Research
```json
{
 "rva": "0x03E8F330",
 "calls": 5,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "() -> void: 143e99cf0 zeroes 0x14ab46220 (wetness, decays in 140d74bf0, overridden by 0x14ab46410) and 0x14ab4622c (the slower level that follows it in 140d74d60); SET_WEATHER_TYPE's last bool (143e950f0) clears the same two; story000 calls it right before SET_WEATHER_TYPE; the bracket forces REMOVE_ after REMOVE_POP_MULTIPLIER_SPHERE (RESET_ would sort after REPORT_CRIME)",
 "scripthook_vi_guess": "REMOVE_SCRIPT_FIRE_POSITION",
 "scripthook_vi_confidence": "inferred-medium"
}
```
