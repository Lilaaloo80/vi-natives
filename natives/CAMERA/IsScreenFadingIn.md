---
ns: CAMERA
confidence: verified-descriptive
---
## IS_SCREEN_FADING_IN

```c
// 0x005D10DBF313339C
BOOL IS_SCREEN_FADING_IN();
```

Returns true while a fade-in is running, that is, the screen is going from black back to the visible world.

### Notes
Scripts pair it with the two other fade checks: one tests `IsScreenFadedIn() or IsScreenFadingIn()` before invoking a camera effect, another tests `IsScreenFadedOut() and not IsScreenFadingIn()` as part of a dead-or-arrested condition.

It takes no argument and has no side effect.

### Not verified
Only the idle state (world visible, no fade running) was observed in the game: it returned false. No fade-in was triggered, since there is no named native to start a fade (scripts use the unnamed camera-effect native `_INITIATE_SCREEN_FADE_OUT` with a hash, which was not run). That it returns true during a fade-in is inferred from its name and its use in scripts, not measured.

## Return value
True while the screen is fading in, false otherwise.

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
 "rva": "0x03CD4960",
 "calls": 59,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x0CECCC63FFA2EF24 (IS_SCREEN_FADING_IN)"
}
```
