---
ns: CAMERA
confidence: verified-descriptive
---
## IS_SCREEN_FADED_IN

```c
// 0x0430B50DC8065BD9
BOOL IS_SCREEN_FADED_IN();
```

Returns true when the screen is fully faded in, that is, the world is visible and no fade effect is covering it.

### Notes
Scripts use it as a guard next to camera and visibility checks: several check it together with `IsGameplayCamRendering` or `IsCinematicCamRendering` and `IsTrackedPedVisible` or a tracked-point visibility test, and one checks `IsScreenFadedIn() or IsScreenFadingIn()` before triggering a camera effect.

It takes no argument and has no side effect.

### Not verified
Only the idle state (world visible, no fade running) was observed in the game: it returned true, with `IsScreenFadedOut` and `IsScreenFadingIn` both false. No fade transition was triggered. There is no named native to start a fade; scripts start fades with the unnamed camera-effect native `_INITIATE_SCREEN_FADE_OUT` (hash, duration in ms,..., 21), which was not run here. The value during a fade-out or while fully faded out is therefore inferred from how scripts combine it with `IsScreenFadedOut` and `IsScreenFadingIn`, not measured.

## Return value
True when the screen is fully faded in (the world is visible), false otherwise.

## Examples
Check that the screen is fully visible

```lua
local fadedIn = IsScreenFadedIn()
local fadedOut = IsScreenFadedOut()
local fadingIn = IsScreenFadingIn()
print(('fadedIn=%s fadedOut=%s fadingIn=%s'):format(tostring(fadedIn), tostring(fadedOut), tostring(fadingIn)))
if fadedIn and not fadingIn then
    print('The screen is fully visible')
end
```

## Research
```json
{
 "rva": "0x03CD48C0",
 "calls": 515,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x37F9A426FBCF4AF2 (IS_SCREEN_FADED_IN)"
}
```
