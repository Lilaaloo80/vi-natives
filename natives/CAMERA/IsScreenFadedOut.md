---
ns: CAMERA
confidence: verified-descriptive
---
## IS_SCREEN_FADED_OUT

```c
// 0x20D007B80AB8D37F
BOOL IS_SCREEN_FADED_OUT();
```

Returns true when the screen is fully faded out, that is, the screen is completely black or covered by a fade.

### Notes
Scripts use it as a condition in state logic: one returns it as the fallback when the player is dead or dying, and another combines it as `dead-or-arrested and faded out and not fading in`.

It takes no argument and has no side effect.

### Not verified
Only the idle state (world visible) was observed in the game: it returned false while `IsScreenFadedIn` was true. No fade transition was triggered, since there is no named native to start a fade (scripts use the unnamed camera-effect native `_INITIATE_SCREEN_FADE_OUT` with a hash, which was not run). The true case is inferred from script usage only.

## Return value
True when the screen is fully faded out, false otherwise.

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
 "rva": "0x03CD4910",
 "calls": 451,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xF5472C80DF2FF847 (IS_SCREEN_FADED_OUT)"
}
```
